# Research: sources/linux/drivers/accel/qaic/qaic_control.c

## Purpose
Implements the QAIC control-plane DRM ioctl (`qaic_manage_ioctl`) and the host side of the QAIC manage protocol over the `QAIC_CONTROL` MHI channel. It translates userspace management transactions into wire-format requests, handles multi-part DMA continuation exchanges, and applies device responses to host DBC ownership/state.

## Important APIs/Data Structures
`struct manage_msg` is the in-memory ioctl payload wrapper. `struct wire_msg` and the `wire_trans_*` structs define the little-endian on-wire protocol. `struct wrapper_msg`/`struct wrapper_list` hold chained MHI transmit fragments. `struct ioctl_resources` tracks temporary DMA mappings, activation queues, and continuation state across retries. Public entry points are `qaic_manage_ioctl()`, `get_cntl_version()`, `qaic_control_open()`, `qaic_control_close()`, `qaic_release_usr()`, `qaic_mhi_ul_xfer_cb()`, `qaic_mhi_dl_xfer_cb()`, and `wake_all_cntl()`.

## Control Flow
`qaic_manage_ioctl()` copies the userspace message, validates device/user liveness through SRCU, and calls `qaic_manage()`. `qaic_manage()` loops through `qaic_manage_msg_xfer()` until no `QAIC_TRANS_DMA_XFER_CONT` response remains. Encoding is split by transaction type: passthrough, DMA transfer, DBC activate/deactivate, and status. `msg_xfer()` queues a matching receive buffer plus the chained MHI transmit buffers, then waits for `resp_worker()` to match the returned sequence number. Decoding applies activate/deactivate side effects to host DBC bookkeeping and propagates device status back to userspace.

## Dependencies
Depends on MHI queueing/preparation APIs, PCI DMA mapping, pinned user pages, scatter-gather helpers, workqueues, wait/completion primitives, DRM file/device plumbing, and QAIC-local helpers from `qaic_data.c` and `qaic_sysfs.c` such as `enable_dbc()`, `disable_dbc()`, `release_dbc()`, and `set_dbc_state()`.

## Integration Points
This file is the only path that allocates coherent DBC request/response queues for user workloads and binds them to `qdev->dbc[]`. `qaic_drv.c` opens/closes the control channel and uses `get_cntl_version()` during boot. `qaic_data.c` consumes the DBC metadata populated here. Device reset handling calls `wake_all_cntl()` so blocking control callers exit promptly.

## Risks
The code carries several synchronization edges: control responses can arrive after the original waiter has gone away, DMA continuation state spans multiple round trips, and DBC activation/deactivation must stay consistent with device state or later activations can stall. CRC behavior is negotiated dynamically after the first status query, so version/CRC mismatches can corrupt later decoding. Pinned user pages and DMA mappings must be fully unwound on every encode or transport failure.

## Test/Build Signals
Built unconditionally with the QAIC driver and exercised indirectly by `DRM_IOCTL_QAIC_MANAGE`. Module parameter `control_resp_timeout_s` exposes timeout tuning. Practical signals are successful control version negotiation, DBC activation/deactivation, CRC error paths (`-EPIPE`), and cleanup after user exit or device reset.
