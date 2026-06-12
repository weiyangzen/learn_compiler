# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00usb.c

## Purpose
`rt2x00usb.c` is the generic USB transport layer for rt2x00 USB devices. It handles vendor control requests, register access buffering, async register reads, URB-based TX/RX queue operations, USB queue flushing and watchdog recovery, endpoint discovery, per-entry URB allocation, probe/disconnect, and PM forwarding.

## Important APIs/Data Structures
- Vendor access: `rt2x00usb_vendor_request()`, `rt2x00usb_vendor_request_buff()`, `rt2x00usb_vendor_req_buff_lock()`, and `rt2x00usb_regbusy_read()`.
- Async reads use local `struct rt2x00_async_read_data` and `rt2x00usb_register_read_async()`.
- Queue execution uses `rt2x00usb_kick_queue()`, `rt2x00usb_flush_queue()`, `rt2x00usb_watchdog()`, and `rt2x00usb_clear_entry()`.
- Device lifecycle uses `rt2x00usb_initialize()`, `rt2x00usb_uninitialize()`, `rt2x00usb_probe()`, `rt2x00usb_disconnect()`, `rt2x00usb_suspend()`, and `rt2x00usb_resume()`.
- Per-entry USB state is defined in `rt2x00usb.h` as URB pointers, including optional beacon guardian URBs.

## Control Flow
Control requests retry until timeout unless fatal USB errors or repeated protocol/timeouts indicate disappearance, in which case `DEVICE_STATE_PRESENT` is cleared. Buffered register access serializes through `csr_mutex` and slices transfers through a 64-byte CSR cache. TX queue kicking walks pending entries, pads the skb to the chip-required length, fills a bulk-out URB, and submits it; completion marks DMA done and queues TX completion work. RX queue kicking submits bulk-in URBs for available entries; completion marks errors, reports DMA done, and queues RX work. Initialization discovers bulk endpoints, assigns missing TX queues to the last available bulk-out endpoint, allocates URBs, and teardown kills anchored/control URBs, cancels work/timers, and frees URBs.

## Dependencies
The file depends on Linux USB core APIs, workqueues, sk_buff padding, rt2x00 queue helpers, and rt2x00lib DMA/TX/RX completion helpers. It includes `rt2x00.h` and `rt2x00usb.h`, and expects chip drivers to provide queue sizes, TX data length calculation, optional TX DMA done handling, and normal rt2x00lib callbacks.

## Integration Points
USB chip drivers call `rt2x00usb_probe()` from their `usb_driver` probe and use these helpers in their `rt2x00lib_ops` for initialization, uninitialization, kicking, flushing, clearing, and register access. The generic queue layer sets `ENTRY_DATA_PENDING`; this file converts those pending entries into URBs and later feeds completions back into rt2x00lib.

## Risks
USB control buffers must be kmalloc-backed; the CSR cache exists to satisfy that requirement, so bypassing it with stack buffers is unsafe. Error handling clears device-present state after fatal or repeated USB errors, which affects all later operations. URB completion and workqueue cleanup ordering is important during disconnect and suspend. Queue flushing with `drop` kills URBs but still relies on completion work to clean queue state.

## Test/Build Signals
Build signals include exported USB symbols resolving for USB chip modules and `CONFIG_PM` conditional suspend/resume prototypes. Runtime signals include successful bulk endpoint discovery, no "CSR cache not available" errors, control requests completing without repeated protocol errors, TX/RX work draining queues, watchdog recovery for DMA timeouts, and disconnect/uninitialize completing without live URBs or work items.
