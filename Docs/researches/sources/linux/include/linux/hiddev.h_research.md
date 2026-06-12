# Research: sources/linux/include/linux/hiddev.h

## Purpose
This header defines in-kernel state and hooks for the legacy USB HIDDEV character-device interface.

## Important APIs/Data Structures
`struct hiddev` tracks minor number, existence/open state, lock, wait queue, HID device pointer, list linkage, list lock, and initialization state. APIs include `hiddev_connect`, `hiddev_disconnect`, `hiddev_hid_event`, and `hiddev_report_event`, with disabled stubs when `CONFIG_USB_HIDDEV` is off.

## Control Flow
HID core connects a device to hiddev when requested or forced, forwards per-usage and per-report events to hiddev readers, and disconnects on removal. Disabled builds return failure for connect and drop events.

## Dependencies
It includes `uapi/linux/hiddev.h` and relies on HID core, mutex, waitqueue, list, and spinlock types.

## Integration Points
It is referenced from `struct hid_device` through hiddev callback fields and connects USB HID devices to the legacy userspace ABI.

## Risks
Open/exist lifetime, waitqueue wakeups, and list locking must handle unplug while userspace holds file descriptors. Since it is legacy ABI, behavior changes can break old tools.

## Test/Build Signals
Build with and without `CONFIG_USB_HIDDEV`. Runtime tests should open hiddev nodes, observe report events, force hiddev connection, and unplug devices while descriptors are open.
