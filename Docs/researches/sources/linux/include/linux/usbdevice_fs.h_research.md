# Research: sources/linux/include/linux/usbdevice_fs.h

## Purpose
Provides kernel-private compat structures for the usbdevfs userspace ABI. It wraps the uapi usbdevice_fs header and defines 32-bit layout variants used by compat ioctl handling.

## Important APIs/Data Structures
Important structures include `usbdevfs_ctrltransfer32`, `usbdevfs_bulktransfer32`, `usbdevfs_disconnectsignal32`, `usbdevfs_urb32`, and `usbdevfs_ioctl32`. They mirror user ABI payloads while representing pointers and fields in 32-bit compat form.

## Control Flow
The USB device filesystem ioctl layer receives commands from 32-bit userspace on a 64-bit kernel, copies these structures, translates compat pointers and sizes to native forms, performs the requested USB operation, and copies results back as needed.

## Dependencies
Includes `uapi/linux/usbdevice_fs.h` and `linux/compat.h`. It depends on USB core devio code and compat syscall infrastructure.

## Integration Points
Used by `/dev/bus/usb` userspace access paths, libusb-like applications, and kernel compat ioctl dispatch for control, bulk, URB, disconnect signal, and driver ioctl operations.

## Risks
Any layout mismatch breaks userspace ABI compatibility. Pointer conversion must be validated to avoid truncation or unsafe access. URB fields with variable buffers need careful copy-in/copy-out and lifetime handling.

## Test/Build Signals
Build signals are USB devio compat builds. Runtime tests should run 32-bit usbdevfs applications on a 64-bit kernel, including control/bulk transfers, URB submission/reaping, disconnect signals, and ioctl forwarding.
