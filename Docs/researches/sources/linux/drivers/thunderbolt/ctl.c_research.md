# Research: sources/linux/drivers/thunderbolt/ctl.c

## Purpose
`ctl.c` implements the Thunderbolt control channel over NHI rings and builds the common configuration command layer used by the rest of the driver. It allocates TX/RX rings, frames control packets, validates CRCs and headers, dispatches asynchronous events, tracks outstanding requests, and exposes synchronous helpers for reset, read, write, acknowledgements, and upstream-port discovery.

## Important APIs/Data Structures
- `struct tb_ctl` is the private control-channel object. It owns the NHI pointer, TX/RX rings, DMA frame pool, preallocated RX packets, request queue lock/list, running state, default timeout, event callback, callback data, and trace index.
- `struct ctl_pkg` wraps a DMA-backed control packet buffer and `struct ring_frame`; allocation/free is centralized in `tb_ctl_pkg_alloc()` and `tb_ctl_pkg_free()`.
- `tb_cfg_request_alloc()`, `tb_cfg_request_get()`, and `tb_cfg_request_put()` manage refcounted `struct tb_cfg_request` objects with a global mutex around kref operations.
- `tb_cfg_request()`, `tb_cfg_request_cancel()`, and `tb_cfg_request_sync()` provide asynchronous, cancelable, and synchronous request execution.
- Public command helpers are `tb_ctl_alloc()`, `tb_ctl_start()`, `tb_ctl_stop()`, `tb_ctl_free()`, `tb_cfg_ack_notification()`, `tb_cfg_ack_plug()`, `tb_cfg_reset()`, `tb_cfg_read_raw()`, `tb_cfg_write_raw()`, `tb_cfg_read()`, `tb_cfg_write()`, and `tb_cfg_get_upstream_port()`.
- `TB_CTL_RX_PKG_COUNT` fixes the number of posted RX buffers at 10, and `TB_CTL_RETRIES` bounds raw read/write retry loops.

## Control Flow
Allocation creates the DMA pool, NHI TX/RX rings, a request queue, and ten persistent RX packages with `tb_ctl_rx_callback()` callbacks. `tb_ctl_start()` starts TX first, then RX, submits all RX buffers, and sets `running`; `tb_ctl_stop()` clears `running`, stops rings, warns on dangling requests, and reinitializes the request queue.

Transmit flow starts in `tb_cfg_request()`: initialize work/list/callback state, enqueue while the channel is running, transmit the request through `tb_ctl_tx()`, and schedule immediate completion if no response is expected. `tb_ctl_tx()` rejects non-dword-aligned or oversized messages, copies dwords to big-endian DMA memory, appends CRC32C, sets SOF/EOF to the package type, and submits to the TX ring.

Receive flow is driven by `tb_ctl_rx_callback()`. It rejects malformed frame sizes, strips and checks the CRC where required, converts the payload to CPU endian, dispatches asynchronous error/event/xdomain/ICM messages through `tb_ctl_handle_event()`, then tries to find a matching active request. A matching request copies the response through its `copy()` callback and schedules `tb_cfg_request_work()` when complete. The RX buffer is always resubmitted unless the ring was canceled.

Raw config read/write helpers build `cfg_read_pkg` or `cfg_write_pkg`, assign sequence numbers per retry, use the generic matcher/copy pair, and retry only on `-ETIMEDOUT`. The higher-level `tb_cfg_read()` and `tb_cfg_write()` translate Thunderbolt protocol errors into Linux errno values and log expected timeout/error cases.

## Dependencies
The file depends on NHI ring primitives (`tb_ring_alloc_tx()`, `tb_ring_alloc_rx()`, `tb_ring_tx()`, `tb_ring_rx()`, `tb_ring_start()`, `tb_ring_stop()`, `tb_ring_free()`), DMA pool APIs, workqueues, wait queues, CRC32C, and the message/register formats from `ctl.h`, `tb_msgs.h`, and `trace.h`. It uses `struct tb_cfg_header`, `cfg_read_pkg`, `cfg_write_pkg`, `cfg_reset_pkg`, `cfg_error_pkg`, and Thunderbolt config-space enums defined elsewhere.

## Integration Points
`domain.c` creates one control channel per domain with `tb_ctl_alloc()` and routes asynchronous callbacks through `tb_domain_event_cb()`. Connection managers, switch/port helpers, EEPROM/DROM code, DMA mailbox code, USB4 proxy operations, and debugfs register access ultimately depend on the config read/write path here. `icm.c` also uses the generic request engine with custom match/copy callbacks for ICM command/response packets.

## Risks
- Request matching is correctness-critical: late responses after timeout are intentionally ignored unless an active request matches, but broken match logic in a caller can complete the wrong request.
- `tb_ctl_stop()` reinitializes a non-empty request queue after warning; callers must cancel or quiesce outstanding requests before stop to avoid lost completions.
- `tb_cfg_request_cancel()` schedules work and waits for the active bit to clear, so request work and queue locking must remain ordered to avoid cancellation hangs.
- RX callback event handling can consume packets before request matching when callbacks return true; connection-manager callback behavior directly affects whether packets become request responses.
- Raw read/write response buffers are stack objects sized for `TB_MAX_CONFIG_RW_LENGTH` assumptions outside this file; callers must respect hardware/config length limits.
- Several validation failures use `WARN()`, which is useful for corrupted protocol state but can be noisy if hardware returns unexpected frames.

## Test/Build Signals
This file is compiled as part of the Thunderbolt driver and has no standalone unit test. Build signals include successful compilation with `CONFIG_THUNDERBOLT`, `CONFIG_TRACING` tracepoint generation, and type-size compatibility with the message structures. Runtime validation comes from successful domain startup, switch enumeration, config-space reads/writes, hotplug acknowledgements, ICM command traffic, and absence of timeout/checksum/header warnings in kernel logs.
