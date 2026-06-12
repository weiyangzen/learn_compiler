# Research: sources/linux/drivers/hid/hid-roccat-koneplus.h

## Purpose
This header defines ROCCAT Kone[+]/Kone XTD protocol sizes, command IDs, report structures, button event types, and driver state.

## Important APIs/Data Structures
Size constants define sysfs file lengths for profile settings/buttons, macro, sensor, TCU, TCU image, talk, info, control, and firmware write. `struct koneplus_actual_profile`, `struct koneplus_info`, `struct koneplus_mouse_report_button`, `struct koneplus_roccat_report`, and `struct koneplus_device` are the primary layouts.

## Control Flow
The header itself has no executable flow. The C file uses control-request enums to select profile pages, command enums for common2 feature reports, and mouse report enums to update profile state and forward userspace events.

## Dependencies
It depends on fixed-width Linux types and packed layout attributes.

## Integration Points
The packed layouts are shared between firmware feature reports, interrupt report decoding, sysfs binary sizes, and the ROCCAT userspace event ABI.

## Risks
Several commands share IDs or represent firmware-writing paths not handled deeply by the driver. Incorrect size constants can break whole-report sysfs transfer. Event type values encode user-visible semantics, so compatibility matters.

## Test/Build Signals
Build verifies names and sizes used by the C driver. Runtime validation should compare sysfs sizes and decoded events against device behavior.
