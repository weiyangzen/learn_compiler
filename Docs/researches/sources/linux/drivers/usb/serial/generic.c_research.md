# Research: sources/linux/drivers/usb/serial/generic.c

## Purpose
This file provides the generic USB serial implementation used both as an optional test/prototype driver and as common helper logic for specific USB serial drivers. It supplies default open/close, write buffering, read processing, throttle/unthrottle, modem-status wait, sysrq/break handling, DCD-change handling, and resume behavior.

## Important APIs and Data Structures
When `CONFIG_USB_SERIAL_GENERIC` is enabled, module parameters `vendor` and `product` populate a two-entry `generic_device_ids` table for the generic test driver. The reusable exported APIs include `usb_serial_generic_open()`, `usb_serial_generic_close()`, `usb_serial_generic_write_start()`, `usb_serial_generic_write()`, `usb_serial_generic_chars_in_buffer()`, `usb_serial_generic_wait_until_sent()`, `usb_serial_generic_submit_read_urbs()`, `usb_serial_generic_process_read_urb()`, `usb_serial_generic_read_bulk_callback()`, `usb_serial_generic_write_bulk_callback()`, `usb_serial_generic_throttle()`, `usb_serial_generic_unthrottle()`, `usb_serial_generic_tiocmiwait()`, `usb_serial_generic_get_icount()`, `usb_serial_handle_dcd_change()`, and `usb_serial_generic_resume()`. Core state lives in `struct usb_serial_port`: read/write URB arrays, `write_fifo`, `write_urbs_free`, `read_urbs_free`, `tx_bytes`, `flags`, `icount`, and tty-port wait queues.

## Control Flow
Generic open clears throttling and submits read URBs when a bulk-in endpoint exists. Writes are appended to the port kfifo, then `usb_serial_generic_write_start()` serializes draining with `USB_SERIAL_WRITE_BUSY`, claims free write URBs, fills them through the driver's `prepare_write_buffer()` hook, submits them, and loops until no data or no URB remains. Write callbacks release URB slots, decrement `tx_bytes`, restart draining, and wake the tty layer. Read callbacks process successful data into the tty flip buffer, mark the read URB free with memory barriers, and resubmit unless the port is stopped or throttled. Throttle sets `USB_SERIAL_THROTTLED`; unthrottle clears it and resubmits free read URBs.

Modem wait logic snapshots `async_icount`, waits on `delta_msr_wait`, and wakes on carrier/control-line changes or hangup. Resume scans initialized ports and restarts reads and writes with `GFP_NOIO`.

## Dependencies
The file depends on the USB serial core, USB URB APIs, tty and tty flip-buffer APIs, kfifo, spinlocks, wait queues, scheduler timeouts, serial counters, optional USB serial console support, and optional magic SysRq support.

## Integration Points
Specific USB serial drivers use these helpers by assigning generic callbacks in their `struct usb_serial_driver` or by calling exported functions from custom callbacks. The generic test driver integrates with `usb_serial_register_drivers()` and can bind one user-supplied VID/PID pair. The tty layer observes write-room, chars-in-buffer, DCD changes, modem-status waits, and flip-buffer pushes generated here.

## Risks
The generic driver is explicitly for testing and one-off prototypes, so production devices should usually be added to a specific driver. Correctness depends on URB-free bitmaps, memory barriers around read URB reuse, and accurate `tx_bytes` accounting. A device without bulk endpoints is rejected, but asymmetric endpoint configurations still need driver-specific expectations. The modem wait path must distinguish real MSR changes from disconnect-driven tty-port deinitialization. Any driver overriding `prepare_write_buffer()` or `process_read_urb()` must preserve the generic assumptions about buffer lengths and URB ownership.

## Test and Build Signals
Build signals include exported symbol resolution for drivers that use generic helpers and optional compilation with `CONFIG_USB_SERIAL_GENERIC`, `CONFIG_USB_SERIAL_CONSOLE`, and `CONFIG_MAGIC_SYSRQ`. Runtime signals include successful generic binding to the configured VID/PID, read URB resubmission across throttle/unthrottle, write FIFO draining across multiple write URBs, correct `write_room()` and `chars_in_buffer()` values, `TIOCMIWAIT` wakeups on `icount` changes, and resume restarting active ports.
