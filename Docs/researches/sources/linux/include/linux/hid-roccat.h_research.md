# Research: sources/linux/include/linux/hid-roccat.h

## Purpose
This header exposes the kernel-facing interface and ioctl number for ROCCAT HID device support.

## Important APIs/Data Structures
`ROCCATIOCGREPSIZE` is the user ABI ioctl for report size retrieval. Under `__KERNEL__`, the file declares `roccat_connect`, `roccat_disconnect`, and `roccat_report_event`, using `struct class`, `struct hid_device`, and report payload pointers.

## Control Flow
ROCCAT HID drivers connect a HID device to the ROCCAT character-device/class layer, receive a minor number, send report events by minor, and disconnect the minor when the HID device is removed.

## Dependencies
It includes `linux/hid.h` and `linux/types.h`, binding it to the generic HID core and Linux fixed-width types.

## Integration Points
The header sits between device-specific ROCCAT HID drivers, the ROCCAT class device implementation, and userspace tools using the ioctl ABI.

## Risks
The minor returned by `roccat_connect` must remain synchronized with disconnect and report delivery. Report sizes must match the device-specific report stream or user readers can misparse events.

## Test/Build Signals
Build signals come from ROCCAT HID driver compilation. Runtime validation should cover connect/disconnect, ioctl report-size queries, and report delivery for supported devices.
