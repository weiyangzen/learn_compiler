# Research: sources/linux/drivers/usb/core/devices.c

## Purpose
This file implements the legacy usbfs/debugfs `devices` listing, producing a textual dump of USB bus topology, device descriptors, configurations, interfaces, endpoints, strings, and root-hub bandwidth usage.

## Important APIs and Data Structures
The exported object is `usbfs_devices_fops`, whose `.read` operation is `usb_device_read()`. Formatting helpers include `usb_dump_device_descriptor()`, `usb_dump_config()`, `usb_dump_interface()`, `usb_dump_endpoint_descriptor()`, and recursive `usb_device_dump()`. It uses `struct usb_bus`, `struct usb_device`, `struct usb_host_config`, `struct usb_interface_cache`, and descriptor structures.

## Control Flow
A read locks the USB bus IDR, iterates registered buses with root hubs, locks each root hub, and recursively dumps the root hub plus children. Each device dump allocates a temporary two-page buffer, formats topology and descriptor data, copies the requested slice to userspace according to file offset, frees the buffer, then recurses into hub children while holding per-device locks.

## Dependencies
The file depends on USB core bus/device structures, HCD root-hub state, usbfs file operations, user-copy helpers, device locks, USB descriptor helpers such as `usb_decode_interval()`, and bus IDR locking from `usb.h`.

## Integration Points
It provides the readable device-topology file under usbfs/debugfs infrastructure. The output consumes parsed configuration data from `config.c`, current interface bindings from USB driver core, and bus bandwidth accounting from HCD code.

## Risks
The output buffer is bounded and can truncate very large descriptor sets. Recursive traversal must respect device locks and hub child lifetime. The listing is observational and can race with topology changes despite bus and device locking. Formatting uses fixed-width legacy fields, so new speeds, classes, or very large descriptor sets can be represented imperfectly.

## Test and Build Signals
Build signals include `usbfs_devices_fops` resolving in USB core and clean compilation of formatting helpers. Runtime signals include readable `devices` output with `T:`, `D:`, `P:`, `C:`, `I:`, `E:`, and root-hub `B:` lines, correct active config/interface markers, and stable reads while devices are added or removed.
