# Research: sources/linux/include/uapi/linux/hiddev.h

## Purpose
This header defines the legacy `hiddev` character-device ioctl ABI. It exposes HID device information, collections, reports, fields, usages, strings, and read event formats to user space.

## Important APIs and Data Structures
Important structs include `hiddev_event`, `hiddev_devinfo`, `hiddev_collection_info`, `hiddev_string_descriptor`, `hiddev_report_info`, `hiddev_field_info`, `hiddev_usage_ref`, and `hiddev_usage_ref_multi`. It defines report IDs and types, field flags, `HID_VERSION`, `HIDIOCG*` and `HIDIOCS*` ioctls, and `HIDDEV_FLAG_*` read-format flags.

## Control Flow
User space queries device info and strings, initializes reports, enumerates reports/fields/usages, reads or writes individual usage values, and optionally changes read flags to receive usage or whole-report events.

## Dependencies
It includes `<linux/types.h>` and relies on ioctl macros from the including environment.

## Integration Points
It integrates with the HID subsystem's legacy hiddev device nodes and user applications that require parsed HID report access rather than raw report bytes.

## Risks
Report, field, and usage indexes must match the device descriptor. Multi-usage requests are bounded by `HID_MAX_MULTI_USAGES`. The legacy ABI may coexist with hidraw, so callers must choose the interface matching their access model.

## Test and Build Signals
Build signals include HID user tools compiling against the ioctl definitions. Runtime signals include successful report enumeration, usage get/set operations, string queries, event reads, and correct behavior for `HIDDEV_FLAG_UREF` and `HIDDEV_FLAG_REPORT`.
