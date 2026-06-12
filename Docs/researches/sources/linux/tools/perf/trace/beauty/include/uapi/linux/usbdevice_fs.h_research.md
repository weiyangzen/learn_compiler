# Research: sources/linux/tools/perf/trace/beauty/include/uapi/linux/usbdevice_fs.h

## Purpose

`usbdevice_fs.h` defines the usbdevfs userspace ABI for direct USB device file operations. It supplies ioctl command numbers, transfer descriptors, URB structures, capability flags, interface/driver controls, stream management, suspend controls, and connection-info formats.

## Important APIs and Data Structures

- Transfer structs include `usbdevfs_ctrltransfer`, `usbdevfs_bulktransfer`, `usbdevfs_iso_packet_desc`, and variable-length `usbdevfs_urb`.
- Device/interface management structs include `usbdevfs_setinterface`, `usbdevfs_disconnectsignal`, `usbdevfs_getdriver`, `usbdevfs_connectinfo`, `usbdevfs_conninfo_ex`, `usbdevfs_ioctl`, `usbdevfs_hub_portinfo`, `usbdevfs_disconnect_claim`, and `usbdevfs_streams`.
- URB flags include short-packet policy, isochronous ASAP, bulk continuation, zero packet, and no interrupt.
- URB types include ISO, interrupt, control, and bulk.
- Capability flags include zero packet, bulk continuation, no packet size limit, scatter/gather, reap after disconnect, mmap, privilege drop, extended connection info, and suspend.
- Ioctls include control/bulk transfer, endpoint reset, interface/configuration selection, driver query, submit/discard/reap URB, disconnect signal, claim/release interface or port, driver passthrough ioctl, hub port info, reset, clear halt, disconnect/connect, capabilities, disconnect-claim, stream allocate/free, privilege drop, speed, extended connection info, and suspend/resume waits.

## Control Flow

Synchronous transfers use `USBDEVFS_CONTROL` or `USBDEVFS_BULK` with a transfer struct. Asynchronous transfers submit a `usbdevfs_urb`, later discard or reap completion, and may deliver a signal when complete. Management ioctls claim interfaces, detach or reconnect drivers, inspect topology, allocate streams, and control suspend behavior.

## Dependencies

The header includes `<linux/types.h>` for UAPI integer and `__user` annotations and `<linux/magic.h>` for USB filesystem magic context. The speed values returned by `USBDEVFS_GET_SPEED` are documented as coming from `linux/usb/ch9.h`, though this file does not include it.

## Integration Points

Perf trace decodes usbdevfs ioctl command numbers and flags using this header. The ABI integrates with `/dev/bus/usb` device nodes, USB core driver binding, hub topology, USB endpoint/URB submission, event signaling, mmap support, and privilege reduction for device access brokers.

## Risks

Variable-length arrays in `usbdevfs_urb`, `usbdevfs_streams`, and `USBDEVFS_CONNINFO_EX(len)` require length-aware decoding. Several ioctls have 32-bit compat variants that must preserve pointer-size behavior. Direct driver ioctls require the embedded `ioctl_code` to encode size and direction correctly. Asynchronous URB lifecycle has races around disconnect, discard, reap, and signal delivery.

## Test and Build Signals

Build signals include ioctl macro availability and compat structure declarations from the consuming environment. Runtime signals include perf trace correctly naming usbdevfs ioctls, tests for submit/reap/discard URBs, capability flag reporting, extended connection info sizing, and disconnect behavior with `USBDEVFS_CAP_REAP_AFTER_DISCONNECT`.
