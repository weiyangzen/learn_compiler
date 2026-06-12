# Research: sources/linux/drivers/usb/core/devio.c

## Purpose
This file implements usbfs per-device character-file access (`/dev/bus/usb/BBB/DDD`) so userspace can read descriptors, mmap DMA buffers, claim interfaces, submit synchronous and asynchronous URBs, manage streams, reset devices/endpoints, control suspend privilege, and receive disconnect/resume notifications.

## Important APIs and Data Structures
Major state structures are `struct usb_dev_state` for each open file, `struct usb_memory` for mmap-backed transfer memory, and `struct async` for submitted async URBs. Public integration objects and functions include `usbdev_file_operations`, `usbfs_driver`, `usb_devio_init()`, `usb_devio_cleanup()`, `usbfs_notify_suspend()`, and `usbfs_notify_resume()`. Internal ioctl handlers implement USBDEVFS control, bulk, reset, set-interface/configuration, submit/reap/discard URB, claim/release interface, driver ioctl forwarding, streams, capabilities, privilege drop, and suspend controls.

## Control Flow
Open looks up the USB device by dev_t, allocates per-file state, links it to the device file list, and initializes queues. Reads return the device descriptor followed by raw configuration descriptors. `mmap` allocates HCD-backed pages and tracks VMA/URB references. Synchronous control and bulk ioctls allocate buffers, validate interface permissions, submit URBs, wait for completion, and copy results. Async URB submission builds an URB from userspace data, validates endpoint/interface access, accounts memory, submits it, and queues completion through `async_completed()`. Reap ioctls wait for completed async entries and copy status/data back. Release and disconnect kill outstanding URBs, unlink state, send optional disconnect signals, and free memory.

## Dependencies
The file depends on USB core, HCD buffer helpers, usbfs UAPI structures, cdev registration, notifier blocks, security checks, credentials and PID references, signal delivery, wait queues, poll, mmap/DMA mapping, scatterlists, compat ioctl support, copy_to/from_user, and runtime PM resume notifications.

## Integration Points
It is linked into `usbcore` and registers the USB device major cdev plus a notifier for add/remove events. It temporarily binds claimed interfaces to the internal `usbfs_driver`, coordinates with USB driver disconnect paths, uses `config.c` raw descriptors for reads, and uses `buffer.c` for mmap memory. Userspace tools such as libusb rely on this ABI.

## Risks
This is a high-risk user/kernel boundary: every ioctl must validate lengths, endpoint direction, interface claims, mmap offsets, privileges, and disconnect races. Async completion crosses interrupt context, signal delivery, user memory copying, and device removal. Memory accounting via `usbfs_memory_mb` prevents unbounded transfer allocation but must include URB, scatterlist, and mmap cases. Suspend privilege controls can block autosuspend and must be released reliably.

## Test and Build Signals
Build signals include `usbcore` linking with cdev, notifier, compat, DMA, and usbfs UAPI support. Runtime tests should cover descriptor reads, libusb open/claim/release, control and bulk transfers, async submit/reap/discard, isochronous URBs, mmap buffers, disconnect during pending I/O, reset and clear-halt ioctls, stream allocation, privilege dropping, suspend/resume wait behavior, and memory-limit enforcement.
