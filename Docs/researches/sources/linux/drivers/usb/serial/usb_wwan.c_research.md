# Research: sources/linux/drivers/usb/serial/usb_wwan.c

## Purpose
`usb_wwan.c` implements shared USB serial helper logic for GSM/WWAN modem-style drivers. It provides multi-URB bulk read/write queues, CDC-style DTR/RTS setup, modem-control state accessors, autosuspend-aware write queuing, port probe/remove allocation, close cleanup, and optional suspend/resume support.

## Important APIs/data structures
The file exports the helper functions declared in `usb-wwan.h`: `usb_wwan_dtr_rts`, `usb_wwan_tiocmget`, `usb_wwan_tiocmset`, `usb_wwan_write`, `usb_wwan_write_room`, `usb_wwan_chars_in_buffer`, `usb_wwan_open`, `usb_wwan_close`, `usb_wwan_port_probe`, `usb_wwan_port_remove`, and PM helpers under `CONFIG_PM`.

It uses `struct usb_wwan_intf_private` for per-interface suspend/open/in-flight state and feature flags, and `struct usb_wwan_port_private` for per-port URB arrays, buffers, busy bitmask, delayed anchor, modem signal state, and transmit timestamps.

## Control flow
`usb_wwan_port_probe()` requires both bulk-in and bulk-out sizes, allocates port-private state, initializes the delayed anchor, allocates four page-sized input buffers/URBs and four output buffers/URBs, and stores the private pointer. `usb_wwan_open()` submits the interrupt URB if present, submits all input URBs, increments open-port count under `susp_lock`, enables remote wakeup on first open, and balances the core's autopm reference.

`usb_wwan_write()` walks available output URBs, skips busy ones unless they appear stuck for more than ten seconds, takes an async autopm reference, copies data into an URB buffer, and either anchors it on the delayed list while suspended or submits it immediately while incrementing `in_flight`. `usb_wwan_outdat_callback()` wakes tty writers, drops autopm, decrements in-flight, and clears the matching busy bit. `usb_wwan_indat_callback()` pushes received bulk data to the tty flip buffer and resubmits the read URB unless the status is fatal.

`usb_wwan_close()` decrements open-port count and remote wakeup, drains delayed writes while clearing busy bits and autopm references, kills all input/output/interrupt URBs, and takes a no-resume autopm reference to rebalance open. Suspend rejects autosuspend when writes are in flight, marks the interface suspended, and kills URBs. Resume resubmits interrupt URBs, delayed output URBs, and input URBs for initialized ports.

## Dependencies
The implementation depends on USB anchors, USB autosuspend APIs, tty flip-buffer APIs, the USB serial core, atomic bit operations, jiffies timing, page allocation for input buffers, and the shared declarations in `usb-wwan.h`.

## Integration points
WWAN subdrivers embed these functions into their `struct usb_serial_driver` callbacks. `usb_wwan_send_setup()` uses `USB_CDC_REQ_SET_CONTROL_LINE_STATE` when a subdriver sets `use_send_setup`, integrating tty DTR/RTS state with CDC-like modem interfaces. The helpers coordinate with the USB serial core's open autosuspend reference and PM callbacks.

## Risks
Several comments flag insufficient locking for modem-control state and `chars_in_buffer()` checks. Busy output URBs are force-unlinked after a timeout, which can recover stuck writes but may reorder or drop data. Delayed URB handling must keep busy bits and autopm references balanced across close and resume. All helper users share fixed queue depth and buffer sizes, which may not match every modem. Resume holds `susp_lock` while submitting URBs, so helper users must avoid callback assumptions that conflict with that lock.

## Test/build signals
Build validation should cover exported symbols and both PM/non-PM configurations. Runtime tests should include port probe allocation failure unwinding, open submitting all RX URBs, bulk read delivery and resubmission, multi-URB writes and write-room accounting, stuck URB unlink behavior, DTR/RTS setup when enabled and rejection when disabled, zero-length-packet flag behavior when enabled, close cleanup of active and delayed URBs, autosuspend rejection with in-flight writes, and resume resubmission of delayed and RX URBs.
