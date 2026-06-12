# Research: sources/linux/drivers/usb/core/file.c

## Purpose
This file implements USB major-number dispatch and usbmisc class-device registration for USB interface drivers that expose character devices. It owns the minor-to-file-operations table behind `/dev` nodes using the USB major and provides registration helpers for class drivers.

## Important APIs and Data Structures
`usb_minors[MAX_USB_MINORS]` maps minor numbers to driver-provided `struct file_operations`; `minor_rwsem` protects the table. `usb_fops` is the major-level file operations table whose `.open` method is `usb_open()`. `usbmisc_class` is the class used for device nodes, and `usb_devnode()` delegates optional node naming or mode selection to `struct usb_class_driver`.

The exported driver-facing APIs are `usb_register_dev()` and `usb_deregister_dev()`. Core initialization uses `usb_major_init()` to call `register_chrdev(USB_MAJOR, "usb", &usb_fops)` and `usb_major_cleanup()` to unregister it.

## Control Flow
When a user opens a USB character device, `usb_open()` takes `minor_rwsem` for reading, gets the file operations registered for the inode minor with `fops_get()`, swaps them into the open file via `replace_fops()`, and invokes the real driver's `open()` method if present. If no operations are registered for the minor, open fails with `-ENODEV`.

`usb_register_dev()` validates that the class driver provides file operations and that the interface does not already own a minor. It selects a free minor, starting at `class_driver->minor_base` unless dynamic minors are configured, records `class_driver->fops`, stores the minor in `intf->minor`, formats the class-device name with the minor offset, and calls `device_create()` under `usbmisc_class`. If device creation fails, it rolls back the minor table and interface minor. `usb_deregister_dev()` removes the class device, clears the minor table slot under the write semaphore, clears `intf->usb_dev`, and resets `intf->minor` to `-1`.

## Dependencies
The file depends on Linux character-device registration, the device class model, read-write semaphores, module file-operation references, and USB interface/class-driver structures from `<linux/usb.h>`. It also relies on `USB_MAJOR` and `struct usb_interface` fields `minor` and `usb_dev` being maintained by usbcore and class drivers.

## Integration Points
USB interface drivers call `usb_register_dev()` from probe after binding an interface and call `usb_deregister_dev()` during disconnect or unbind. `driver.c` explicitly notes that interface-driver registration no longer allocates minors automatically, making this file the opt-in path for drivers that need character devices. User-space integration is through `usbmisc_class`, major/minor device nodes, and optional class-driver `devnode` callbacks.

## Risks
Minor-table lifetime is critical: `usb_deregister_dev()` removes the table entry so new opens fail, but existing file descriptors rely on the driver's file operations and private lifetime management. Drivers must deregister on disconnect to avoid stale minors. Name formatting uses a fixed 20-byte buffer and `class_driver->name` as a format string, so class-driver names must be designed for the minor offset. With static minors, poorly chosen `minor_base` ranges can collide or exhaust the 256-entry table.

## Test and Build Signals
Build coverage requires USB core character-device support. Runtime signals include successful registration of the USB major, creation of `usbmisc` class devices with expected names and major/minor numbers, opens dispatching to the class driver's real `open()`, minor reuse after deregistration, correct behavior with `CONFIG_USB_DYNAMIC_MINORS`, and `-ENODEV` for opens racing after disconnect.
