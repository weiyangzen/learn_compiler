# Research: sources/linux/drivers/hid/hid-roccat-savu.h

## Purpose
This header defines the ROCCAT Savu special interrupt report layout, event type constants, and translated userspace report layout.

## Important APIs/Data Structures
`struct savu_mouse_report_special` describes report number 3 with type and two data bytes. `enum savu_mouse_report_button_types` assigns profile, quicklaunch, timer, CPI, sensitivity, and multimedia event codes. `struct savu_roccat_report` is the compact event payload emitted to userspace.

## Control Flow
The header has no runtime flow. The C driver uses the report number and structures to filter raw events and translate special reports for the ROCCAT char device.

## Dependencies
It depends only on Linux fixed-width type definitions and packed layout support.

## Integration Points
The layouts define the ABI between Savu firmware interrupt reports and ROCCAT userspace event consumers.

## Risks
Only two event data bytes are represented. Event code comments describe firmware semantics that userspace must interpret consistently.

## Test/Build Signals
Build checks struct and enum usage. Runtime validation is special report capture and comparison with emitted ROCCAT reports.
