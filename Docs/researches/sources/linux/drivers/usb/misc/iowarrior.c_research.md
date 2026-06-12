# Research: sources/linux/drivers/usb/misc/iowarrior.c

## Purpose
This file implements native character-device support for Code Mercenaries IO-Warrior USB HID-style I/O devices. It provides raw report reads and writes, limited ioctl support, polling, and product-specific handling for low-speed and full-speed variants.

## Important APIs/data structures
`struct iowarrior` stores the USB device/interface, interrupt endpoints, read URB and buffer, ring-like read queue, wait queues, atomic indices and write counters, product ID, report size, serial string, and an anchor for asynchronous writes.

Important functions include `iowarrior_probe()`, `iowarrior_disconnect()`, `iowarrior_open()`, `iowarrior_release()`, `iowarrior_read()`, `iowarrior_write()`, `iowarrior_ioctl()`, `iowarrior_callback()`, and `iowarrior_write_callback()`. IOCTL command structures come from `linux/usb/iowarrior.h`.

## Control flow
Probe allocates state, finds the interrupt-in endpoint and product-specific interrupt-out endpoint when needed, determines report size, allocates the read URB and queue, reads an 8-character serial string, optionally sets HID idle on interface 0, stores interface data, and registers a USB class minor under `iowarrior%d`.

Open is exclusive and starts the interrupt-in URB. The read callback filters duplicate interface-0 reports, enqueues reports with an added serial byte, handles queue overflow by dropping the oldest report, and resubmits itself. Reads require a count equal to report size or report size plus serial byte and block until queue data exists. Writes use synchronous HID SET_REPORT for IOW24/40-style devices and asynchronous interrupt-out URBs for IOW56/28/100-style devices. IOCTLs support synchronous write, synchronous read, and device info.

## Dependencies
The file depends on USB core, HID class request constants, USB class-device registration, mutexes, wait queues, poll support, atomics, anchors, and the IO-Warrior UAPI header.

## Integration points
Userspace integrates through `/dev/usb/iowarrior%d` device nodes, read/write, poll, and IOCTLs. The driver binds many Code Mercenaries product IDs and uses USB HID class control requests for devices that do not use interrupt-out writes.

## Risks
The read queue is small and overflow drops old data while signaling through `overflow_flag`. Product-specific report sizes can diverge from endpoint max packet size and must stay correct. Asynchronous write accounting uses atomics and callbacks; error paths must decrement `write_busy`. The driver supports one opener per interface and defers freeing on disconnect when open. Duplicate filtering on interface 0 assumes stable report semantics.

## Test/build signals
Build signals include the USB ID table, class driver, and `module_usb_driver()`. Runtime signals include correct minor creation, exclusive open, interrupt-in URB resubmission, read blocking/nonblocking behavior, synchronous and asynchronous write paths by product ID, ioctl `IOW_GETINFO`, poll readiness, queue overflow handling, and safe disconnect with outstanding writes killed.
