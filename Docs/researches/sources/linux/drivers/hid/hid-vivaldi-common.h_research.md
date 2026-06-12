# Research: sources/linux/drivers/hid/hid-vivaldi-common.h

## Purpose
Declares the shared Vivaldi HID helper callback and exported sysfs attribute groups used by ChromeOS Vivaldi keyboard drivers.

## Important APIs/Data Structures
- Forward declarations for `struct hid_device`, `struct hid_field`, and `struct hid_usage`.
- `vivaldi_feature_mapping()`: feature mapping callback prototype.
- `vivaldi_attribute_groups[]`: exported attribute group list for driver `.dev_groups`.

## Control Flow
This header has no executable control flow; it exposes the common helper contract to Vivaldi driver implementations.

## Dependencies
- Relies on including C files to provide HID type definitions before use.
- Implemented by `hid-vivaldi-common.c`.

## Integration Points
- Included by `hid-vivaldi.c`.
- Lets a concrete HID driver attach the shared `.feature_mapping` callback and sysfs groups without duplicating feature-report parsing logic.

## Risks
- The header does not expose the driver-data layout requirement documented in the C helper beyond the function contract; callers must know to store `struct vivaldi_data` first.
- Attribute group lifetime depends on the exported const array in the common module.

## Test/Build Signals
- Compile-time prototype checking between `hid-vivaldi.c` and `hid-vivaldi-common.c`.
- Runtime behavior is validated through the common C file's sysfs attribute.
