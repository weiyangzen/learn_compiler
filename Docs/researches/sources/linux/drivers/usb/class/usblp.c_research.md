# Research: sources/linux/drivers/usb/class/usblp.c

## Purpose
This file implements the USB Printer Class driver. It exposes USB printers and printer cables as `lp%d` character devices under `usb/`, supports bulk print data, optional bidirectional reads, IEEE 1284 device ID queries, printer status, protocol switching, and selected legacy printer ioctls.

## Important APIs/Data Structures
- `struct usblp` stores the USB device/interface, locks, read/status buffers, anchored URBs, wait queues, interface number, supported protocol table, current protocol, minor, completion/status fields, quirk flags, open/present flags, bidirectional state, and cached IEEE 1284 device ID string.
- `usblp_fops` implements read, write, poll, ioctl, open, release, and no-op seek.
- `usblp_class` registers `lp%d` devices with a `usb/%s` devnode.
- `usblp_ids[]` matches USB printer class protocols 1, 2, and 3, plus a bad-class Epson quirk.
- `quirk_printers[]` marks devices needing unidirectional behavior, vendor init handling, or bad-class matching.
- Ioctl definitions provide device ID, protocol query/set, HP channel selection, bus address, VID/PID, soft reset, and old-style `LPGETSTATUS`/`LPABORT`.

## Control Flow
Probe allocates `struct usblp`, initializes locks, wait queues, URB anchor, buffers, and interface references, detects device quirks, scans alternate settings with `usblp_select_alts()`, selects the preferred protocol with `usblp_set_protocol()`, caches the IEEE 1284 device ID, stores interface data, marks the device present, and registers the USB class device.

Open finds the interface by minor, rejects missing or already-open devices, takes a runtime PM reference, marks the file in use, initializes write/read completion state, and starts an initial bidirectional read if supported. Writes serialize through `wmut`, wait for the previous write to complete, submit one bulk OUT URB per chunk up to 8192 bytes, then wait for completion and account the actual written length. Read waits for a completed bulk IN URB, copies available data from the read buffer, and submits the next read when the buffer is drained.

URB callbacks store transfer result or byte count, set completion flags, wake waiters, and free the URB. Poll watches read and write wait queues and reports readable/writable/hangup state. Ioctl handling covers both modern printer ioctls and legacy line-printer status/abort commands under `usblp->mut`.

Protocol selection scans alternate settings for printer subclass protocol 1, 2, or 3 and the expected bulk endpoints. It honors the `proto_bias` module parameter, otherwise prefers protocol 2, then 1, then 3. Disconnect deregisters the class device, marks the instance not present, wakes waiters, kills/poisons anchored URBs, and frees immediately if the device is not open; otherwise cleanup is deferred to release. Suspend kills anchored URBs, and resume restarts bidirectional reads when needed.

## Dependencies
- Linux USB core and USB class device registration, character-device file operations, polling, user-copy helpers, wait queues, mutexes, spinlocks, anchored URBs, runtime PM, and legacy `linux/lp.h` ioctl/status definitions.
- USB Printer Class requests for get ID, get status, and reset.
- IEEE 1284 device ID string format with a big-endian length prefix.

## Integration Points
- Presents printers to userspace as classic line-printer devices.
- Exposes the cached IEEE 1284 ID through the `ieee1284_id` sysfs attribute.
- Supports CUPS and older printer-management tools through both data I/O and compatibility ioctls.
- Allows runtime alternate-protocol switching for tools that need USB printer protocol 3.

## Risks
- The driver is single-open and mostly synchronous; nonblocking writes can leave URBs outstanding until close/disconnect cleanup.
- Protocol switching must kill active URBs before changing alternate settings.
- Some printers report bidirectional support but malfunction on reads; quirk coverage is required to avoid corrupting print data.
- The code intentionally maps many USB errors to `-EIO` for historical userspace behavior, which can hide detailed failure causes.
- Disconnect while open relies on present/used flags, waitqueue wakeups, and deferred cleanup ordering.
- Device ID strings may contain serial numbers and variable lengths; cache bounds and length-prefix handling must stay correct.

## Test/Build Signals
- Build coverage requires `CONFIG_USB_PRINTER`.
- Runtime signals include `/dev/usb/lp*` creation, open/release, large writes split into 8192-byte URBs, bidirectional reads, poll readiness, IEEE 1284 sysfs and ioctl reads, protocol query/switch, soft reset, printer status, suspend/resume, unplug while open, and quirked unidirectional printers.
