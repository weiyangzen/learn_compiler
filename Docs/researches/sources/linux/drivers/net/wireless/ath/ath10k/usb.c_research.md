# Research: sources/linux/drivers/net/wireless/ath/ath10k/usb.c

## Purpose

`usb.c` implements the ath10k USB bus binding and HIF adapter for Qualcomm Atheros USB WLAN devices. It translates USB endpoint descriptors into ath10k logical pipes, manages URB context pools, submits bulk/control transfers, dispatches HTC frames upward, and registers the `ath10k_usb` kernel USB driver. The file is explicitly marked as incomplete at probe time, so it should be treated as functional scaffolding plus limited device support rather than a mature transport.

## Important APIs/Data Structures

- `ath10k_usb_hif_ops` is the main integration surface with ath10k core HIF. It supplies transmit, diagnostic read/write, BMI exchange, start/stop, service-to-pipe mapping, queue accounting, and power hooks.
- `ath10k_usb_driver` is the kernel `struct usb_driver` registered by `module_usb_driver()`. It binds probe, disconnect, PM callbacks, and the USB device ID table.
- `ath10k_usb_ids` currently lists `USB_DEVICE(0x13b1, 0x0042)` for Linksys WUSB6100M.
- `ath10k_usb_pipe` instances are allocated in `ar_usb->pipes[]` and carry endpoint address, USB pipe handle, URB pool counters, submitted URB anchor, completion work, and completion skb queue.
- `ath10k_urb_context` objects are reusable per-pipe bookkeeping records that attach an skb and ath10k/pipe pointer to a submitted URB.
- `ath10k_usb_submit_ctrl_out()`, `ath10k_usb_submit_ctrl_in()`, and `ath10k_usb_ctrl_msg_exchange()` wrap USB vendor control messages for BMI and diagnostic traffic.

## Control Flow

Probe begins in `ath10k_usb_probe()`: the driver assumes USB chipsets are QCA9377-like, creates an ath10k core instance with `ATH10K_BUS_USB`, adds NAPI, creates USB resources, records vendor/product IDs, and registers the core using high-latency bus parameters. `ath10k_usb_create()` initializes interface data, locks, work queues, diagnostic buffers, and endpoint-derived pipe resources.

Endpoint setup flows through `ath10k_usb_setup_pipe_resources()`. It walks the current interface endpoints, ignores zero-size descriptors, maps known endpoint addresses with `ath10k_usb_get_logical_pipe_num()`, computes kernel USB pipe handles for bulk/interrupt/isochronous descriptors, marks TX pipes, and allocates a pool of URB contexts per recognized pipe.

Runtime start calls `ath10k_usb_hif_start()`, which enables NAPI, posts RX transfers on the RX data pipe, and sets TX pipe threshold counters. RX submission is handled by `ath10k_usb_post_recv_transfers()`, which allocates skb buffers and URBs, anchors/submits bulk URBs, and returns contexts to the free pool on failure. RX completion queues completed skbs to `io_comp_queue`, schedules per-pipe work, recycles the URB context, and posts more receives when free URBs accumulate. TX uses `ath10k_usb_hif_tx_sg()` to submit one URB per scatter-gather item and `ath10k_usb_transmit_complete()` to recycle contexts and enqueue completions.

The completion work handler, `ath10k_usb_io_comp_work()`, dequeues skbs and routes them to `ath10k_usb_tx_complete()` or `ath10k_usb_rx_complete()` based on pipe flags. RX completion validates HTC endpoint/service state, payload and trailer lengths, processes HTC trailers, strips headers/trailers, calls the endpoint RX callback, and schedules NAPI when the core is registered.

Shutdown and removal paths call `ath10k_usb_flush_all()`, `ath10k_usb_cleanup_pipe_resources()`, `ath10k_usb_destroy()`, core unregister/destroy, and NAPI deletion. PM suspend flushes all URBs; PM resume reposts RX data transfers.

## Dependencies

This file depends on Linux USB, workqueue, skbuff, NAPI, and module infrastructure. Within ath10k it depends on `debug.h`, `core.h`, `bmi.h`, `hif.h`, `htc.h`, and `usb.h`. It also calls into HTC (`ath10k_htc_notify_tx_completion()`, `ath10k_htc_process_trailer()`), HTT high-latency RX (`ath10k_htt_rx_hl_indication()`), core NAPI helpers, core register/unregister/create/destroy helpers, and ath10k logging/tracing primitives.

## Integration Points

- Kernel USB core invokes `ath10k_usb_probe()`, `ath10k_usb_disconnect()`, and PM callbacks from `ath10k_usb_driver`.
- ath10k core interacts with the bus through `ath10k_usb_hif_ops`.
- HTC services are mapped to USB pipes by `ath10k_usb_hif_map_service_to_pipe()`: control/WMI use TX control and RX data, HTT data uses TX data low priority and RX data.
- BMI firmware bootstrap and diagnostic register access use vendor control requests rather than bulk pipes.
- RX data ultimately feeds HTC endpoint callbacks and HTT high-latency NAPI polling.

## Risks

- Probe prints a warning that USB support is incomplete, so functional gaps are expected.
- `ath10k_usb_hif_suspend()` and `ath10k_usb_hif_resume()` return `-EOPNOTSUPP` under `CONFIG_PM`, while USB interface PM callbacks still flush/repost transfers. Runtime PM behavior is therefore limited and potentially inconsistent with higher layers.
- Endpoint support depends on fixed endpoint addresses; unknown endpoints are ignored and missing required endpoints may not fail early.
- RX is only explicitly started on `ATH10K_USB_PIPE_RX_DATA`; RX control/data2/int pipes are allocated but not generally posted by start.
- URB context counters are protected by `cs_lock`, but actual USB completion/workqueue ordering remains sensitive during disconnect, suspend, and flush.
- `ath10k_usb_submit_ctrl_in()` copies `size` bytes from the temporary buffer regardless of actual positive return length; short control transfers are not surfaced as size mismatches except in diagnostic read's separate `resp_len` check, which the lower helper does not update.

## Test/Build Signals

- Build coverage requires the ath10k USB object to compile with Linux USB support and the ath10k core, HIF, HTC, BMI, and HTT high-latency symbols available.
- Static checks should focus on URB lifecycle, anchor use, skb ownership comments, workqueue cancellation, and PM/disconnect races.
- Runtime smoke signals include probe binding to `13b1:0042`, the incomplete-support warning, endpoint setup debug logs, successful BMI control exchanges, RX URB submission logs, HTC endpoint connection warnings, and NAPI poll debug output.
- Functional testing needs USB firmware boot, WMI control traffic over HTC, HTT RX indication, TX completion delivery, disconnect under traffic, and suspend/resume attempts.
