# Research: sources/linux/include/uapi/linux/hid.h

## Purpose
This header provides common HID class constants for user-visible Linux HID interfaces. It names USB HID class/subclass/protocol values, HID report types, class requests, descriptor types, and the maximum report descriptor size.

## Important APIs and Data Structures
`USB_INTERFACE_CLASS_HID`, boot subclass, keyboard/mouse protocol constants, `enum hid_report_type`, `enum hid_class_request`, `HID_DT_*` descriptor constants, and `HID_MAX_DESCRIPTOR_SIZE` define shared HID protocol values.

## Control Flow
There is no executable code. HID clients use these constants when decoding descriptors, selecting report type, or forming class request operations in higher-level HID interfaces.

## Dependencies
The file is self-contained and uses numeric USB/HID protocol constants.

## Integration Points
It is included by `hidraw.h` and related HID user APIs, and it aligns Linux UAPI naming with the USB HID specification.

## Risks
Report type and descriptor constants must match USB HID values exactly. Consumers must still parse actual report descriptors because these constants do not describe device-specific report layouts.

## Test and Build Signals
Build signals are HID tools and headers compiling cleanly. Runtime signals include correct descriptor size validation, report type selection, and keyboard/mouse boot protocol handling where applicable.
