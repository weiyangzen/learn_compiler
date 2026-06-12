# Research: sources/linux/include/uapi/linux/usbdevice_fs.h

## Purpose
This header defines the usbfs userspace ABI for controlling USB devices through `/dev/bus/usb`, including control/bulk transfers, URB submission, interface claiming, reset, streams, capabilities, and suspend control.

## Important APIs/Data Structures
Structures include `usbdevfs_ctrltransfer`, `usbdevfs_bulktransfer`, `usbdevfs_setinterface`, disconnect signal and driver-query structures, connection info, URB and iso packet descriptors, ioctl forwarding, hub port info, disconnect-claim, and streams. Flags define URB behavior and usbfs capabilities. Ioctls cover control/bulk transfer, endpoint reset/clear halt, interface/configuration selection, driver query, URB submit/discard/reap, disconnect/connect, port claim/release, capabilities, stream allocation/free, privilege drop, speed query, extended connection info, and suspend wait/allow/forbid.

## Control Flow
Userspace opens a usbfs device node, claims interfaces, issues synchronous transfers or submits asynchronous URBs, reaps completions, and releases or resets resources. Capability and connection-info ioctls gate optional behavior.

## Dependencies
It depends on Linux types, ioctl macros, time structures, and USB constants from related headers.

## Integration Points
It integrates libusb-style tooling, USB diagnostics, firmware loaders, and user-mode drivers with kernel USB device access.

## Risks
URB pointers, iso descriptors, and 32-bit compatibility variants are layout-sensitive. Userspace must manage interface ownership and URB lifetime correctly, especially across disconnects.

## Test/Build Signals
Build signals include libusb/user-driver compilation against structs and ioctls. Runtime signals include successful interface claim, control and bulk transfer, URB completion reaping, disconnect handling, and capability probing.
