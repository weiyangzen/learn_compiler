# Research: sources/linux/drivers/usb/usb-skeleton.c

## Purpose
This file is the Linux USB skeleton driver example. It demonstrates how a USB driver binds to a device, creates a character device, performs bulk IN/OUT I/O with URBs, handles disconnect/reset/suspend, and manages object lifetime.

## Important APIs and Data Structures
`struct usb_skel` stores the USB device/interface, write semaphore, submitted-URB anchor, bulk-in URB and buffer, endpoint addresses, error state, read-in-progress flag, kref, I/O mutex, disconnected flag, and read waitqueue. The driver registers a `struct usb_driver`, `struct usb_class_driver`, and `file_operations` for open, release, flush, read, write, and llseek.

## Control Flow
Probe allocates state, finds one bulk-in and one bulk-out endpoint, allocates the read URB/buffer, stores interface data, and registers a minor device. Open finds the interface by minor, enables autosuspend usage, takes a kref, and stores private data. Reads serialize with `io_mutex`, wait for any active read URB, consume buffered data, or submit a new bulk-in URB. Writes limit in-flight URBs with a semaphore, allocate coherent memory, copy user data, submit a bulk-out URB, and release resources in completion. Disconnect prevents new I/O, kills active URBs, deregisters the minor, and drops the kref.

## Dependencies
The file depends on USB core driver/class APIs, URBs, USB anchors, coherent DMA allocation, krefs, semaphores, waitqueues, mutexes, spinlocks, and user-copy helpers.

## Integration Points
It binds to placeholder vendor/product IDs `0xfff0:0xfff0` and exposes `/dev/skel%d` minors starting at 192. It integrates with USB autosuspend and reset hooks through `supports_autosuspend`, suspend/resume, pre-reset, and post-reset callbacks.

## Risks
This is a teaching driver with placeholder IDs and generic behavior. I/O races are controlled by `io_mutex`, but users adapting it must revisit endpoint selection, transfer sizing, reset semantics, and error propagation. Writes are asynchronous and only report completion errors on later operations or flush.

## Test and Build Signals
Build signals are successful compilation as a USB driver with character-device registration. Runtime signals include probe logs, `/dev/skel*` node creation, successful bulk reads/writes, bounded write concurrency, clean disconnect while files are open, and `-EPIPE` surfaced after reset.
