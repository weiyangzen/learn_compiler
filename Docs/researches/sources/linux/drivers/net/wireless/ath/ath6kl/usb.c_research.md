# Research: sources/linux/drivers/net/wireless/ath/ath6kl/usb.c

## Purpose
`usb.c` is the USB HIF transport implementation for ath6kl AR600x devices. It discovers USB endpoints, allocates pipe/URB resources, maps HTC/WMI services to USB pipes, implements bulk RX/TX, vendor control requests for BMI and diagnostic access, basic PM hooks, and USB probe/disconnect integration with ath6kl core.

## Important APIs/Data Structures
- `enum ATH6KL_USB_PIPE_ID` defines logical TX/RX control, data, data2, and interrupt pipes.
- `struct ath6kl_usb_pipe` tracks URB context free lists, submitted anchors, endpoint descriptors, queue thresholds, completion work, and completion skb queues.
- `struct ath6kl_usb` stores the USB device/interface, pipe array, diagnostic buffers, workqueue, core pointer, and pipe lock.
- `struct ath6kl_urb_context` binds a pipe, skb, and ath6kl pointer to a submitted URB.
- `ath6kl_usb_ops` fills the HIF pipe transport operations for diag, BMI, power, stop, pipe send/mapping, queue depth, scatter no-op, suspend, and resume.
- USB control structures encode diagnostic read/write commands and responses.

## Control Flow
Probe logs descriptors, creates USB transport state and pipe resources from endpoint descriptors, creates ath6kl core, assigns HIF type/ops, sets USB-specific mailbox/BMI sizes, and initializes core with pipe HTC. Starting HIF posts RX bulk URBs and sets TX resource thresholds. RX URB completion queues received skbs to pipe work, returns the URB context to the free list, and reposts receives when enough contexts are available. TX submission takes a free URB context, submits a bulk URB, optionally sets `URB_ZERO_PACKET`, and queues completion work that calls `ath6kl_core_tx_complete()`.

BMI and diagnostic operations use vendor-specific USB control messages. HTC service mapping sends control traffic over the control TX pipe but receives large control responses on the data RX pipe; BE/BK/VI/VO map to low or medium TX data pipes based on firmware capability and receive on data RX. Disconnect stops tx/rx, waits briefly for reboot, cleans core, kills URBs, destroys pipe resources, buffers, and workqueue.

## Dependencies
The file depends on Linux USB core APIs, ath6kl debug/core headers, HTC pipe service IDs and firmware capability bits from shared headers, and firmware declarations from hardware constants. It integrates with `ath6kl_core_create/init/cleanup/destroy()`, `ath6kl_core_rx_complete()`, and `ath6kl_core_tx_complete()`.

## Integration Points
- `init.c` uses USB HIF ops for power, BMI upload, diagnostic access, and cleanup.
- HTC pipe mode uses `pipe_send`, `pipe_get_default`, `pipe_map_service`, and `pipe_get_free_queue_number`.
- Firmware capability `ATH6KL_FW_CAPABILITY_MAP_LP_ENDPOINT` changes VI/VO uplink pipe mapping.
- USB PM hooks flush and repost RX transfers outside cfg80211 WOW support, which this file marks unsupported.
- Module device table binds vendor/product IDs and firmware declarations advertise AR6004 USB firmware assets.

## Risks
URB context accounting must match submitted, completed, killed, and freed URBs; resource leaks are logged during pipe cleanup. RX reposting depends on threshold logic and can stall if contexts are not returned. Vendor control messages copy through temporary buffers and fixed diagnostic buffers; mismatched command sizes or endianness break BMI/diag. USB suspend/resume is minimal and does not implement cfg80211 WOW. Some endpoints are intentionally ignored, and control RX pipe is no longer used for normal receive posting.

## Test/Build Signals
Build signals include `module_usb_driver()` registration, USB ID table compilation, and HIF ops linkage. Runtime signals include probe descriptor logs, pipe resource allocation logs, posted RX URBs, TX/RX completion callbacks into core, successful BMI/diagnostic control transfers, and clean disconnect without URB leak messages. Failure signals include pipe setup allocation errors, no URBs left on send, USB submit failures, control message warnings, stalled RX after resume, and unresolved firmware declarations for supported hardware.
