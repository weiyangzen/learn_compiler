# Research: sources/linux/drivers/hid/hid-roccat-pyra.h

## Purpose
This header defines the ROCCAT Pyra firmware protocol layouts, command and size constants, interrupt report types, userspace event payload, and driver state.

## Important APIs/Data Structures
Packed structures include `pyra_settings`, `pyra_profile_settings`, `pyra_info`, `pyra_mouse_event_button`, `pyra_mouse_event_audio`, and `pyra_roccat_report`. Enums define control requests, commands, report numbers, audio controls, button event types, and press/release values. `struct pyra_device` caches active state and profile settings.

## Control Flow
The header has no executable flow. The driver uses its constants to select report pages, size binary sysfs files, decode report number 3 events, and emit compact ROCCAT events.

## Dependencies
It depends on Linux fixed-width integer types and packed layout attributes.

## Integration Points
The structures connect firmware feature reports, HID interrupt reports, sysfs ABI, and ROCCAT userspace event ABI.

## Risks
Comments note repeated tilt events and untested wireless behavior, which are behavior risks for event handling. Profile and CPI fields have compact firmware encodings and must be kept consistent with cached state.

## Test/Build Signals
Build checks type usage. Runtime validation should include sysfs binary sizes, startup profile behavior, CPI/profile events, and audio/button report discrimination.
