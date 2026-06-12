# Research: sources/linux/drivers/usb/serial/cyberjack.c

## Purpose
This file implements the USB serial-style driver for older REINER SCT cyberJack pinpad/e-com chipcard readers. It exposes the reader through a tty-like interface while handling the device's framed bulk protocol and interrupt-driven receive announcements.

## Important APIs/Data Structures
- `struct cyberjack_private` stores pending read byte count, an aggregate write buffer, write-fill count, write-sent count, and a spinlock.
- `cyberjack_port_probe()` allocates private state and submits the interrupt URB.
- `cyberjack_write()` accumulates a complete command frame before submitting the first bulk-out URB.
- `cyberjack_read_int_callback()` interprets interrupt announcements that specify incoming bulk data length.
- `cyberjack_read_bulk_callback()` and `cyberjack_write_bulk_callback()` continue multi-URB reads and writes.

## Control Flow
Port probe starts the interrupt endpoint immediately. Open clears the write halt and resets read/write counters. Writes collect bytes into `wrbuf` until at least the protocol length field is present and the expected frame length has arrived, then send chunks up to the bulk-out size. Write completion submits the next chunk until the frame is fully sent, then frees the write URB slot. Interrupt reads announce pending bulk-in length; if no read is already pending, the driver submits a bulk read. Bulk-read completions push data to the tty and resubmit while `rdtodo` remains nonzero. Close kills read and write URBs.

## Dependencies
The driver depends on USB serial core callbacks, tty flip-buffer APIs, spinlocks, interrupt and bulk URB handling, and the device-specific frame format where bytes 1 and 2 encode payload length.

## Integration Points
It registers one USB serial driver named `cyberjack` for vendor `0x0c4b` product `0x0100`. The USB serial core supplies tty registration, while this driver owns the framed write buffering and interrupt-announced read scheduling.

## Risks
`cyberjack_port_probe()` logs interrupt URB submission failure but returns success, so a device may attach without a working interrupt path. Oversized writes reset the local buffer and drop data. `write_room()` returns a fixed small value and is marked FIXME. The driver is for older devices; later cyberJack models are expected to use userspace/libusb drivers.

## Test/Build Signals
Build signal is `CONFIG_USB_SERIAL_CYBERJACK` producing `cyberjack.o`. Runtime signals include interrupt URB announcements, correct accumulation and chunking of outbound frames, tty delivery of bulk-in data, and no stale `write_urbs_free` state after write completion or error.
