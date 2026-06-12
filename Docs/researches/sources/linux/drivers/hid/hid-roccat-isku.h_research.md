# Research: sources/linux/drivers/hid/hid-roccat-isku.h

## Purpose
This header defines the ROCCAT Isku/Isku FX protocol constants, report sizes, command IDs, special button report layout, translated ROCCAT report layout, and driver state.

## Important APIs/Data Structures
Size constants such as `ISKU_SIZE_MACRO`, `ISKU_SIZE_LIGHT`, and `ISKU_SIZE_KEYS_*` define sysfs binary file lengths. `struct isku_actual_profile` represents the active-profile feature report. `enum isku_commands` maps firmware command IDs. `struct isku_report_button` and `struct isku_roccat_report` describe interrupt input and userspace event payloads. `struct isku_device` stores lock/profile/char-device state.

## Control Flow
The header has no runtime flow. The C driver uses these constants to generate attributes, validate protocol interfaces, read/write active profile reports, and convert report-number-3 button events into ROCCAT events.

## Dependencies
It depends on Linux fixed-width integer types and the mutex type through the C file's kernel includes.

## Integration Points
The sizes and packed layouts must match firmware and userspace tooling expectations. `ISKU_USB_INTERFACE_PROTOCOL` controls which USB interface receives vendor-specific handling.

## Risks
Large binary sizes, especially macro storage, make exact protocol compatibility important. The header exposes several command IDs for firmware write/control that the C file does not actively implement, so userspace or future changes must treat them carefully.

## Test/Build Signals
Build checks constant and type usage. Runtime signals come from successful sysfs file sizes, active profile reads/writes, and correct decoded button events.
