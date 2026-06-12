# Research: sources/linux/drivers/hid/hid-roccat-kovaplus.h

## Purpose
This header defines Kova[+] feature-report sizes, commands, packed report layouts, interrupt event types, translated ROCCAT event format, and driver state.

## Important APIs/Data Structures
Important packed structures include `kovaplus_actual_profile`, `kovaplus_profile_settings`, `kovaplus_profile_buttons`, `kovaplus_info`, `kovaplus_mouse_report_button`, and `kovaplus_roccat_report`. Enums describe control selection requests, commands, mouse report numbers, button event types, and button actions. `struct kovaplus_device` caches profile data and current runtime state.

## Control Flow
The header has no executable flow. The C driver uses it to size sysfs binary attributes, select profile pages, decode report number 3 events, and maintain active profile/CPI/sensitivity.

## Dependencies
It depends on Linux fixed-width types and packed layout support.

## Integration Points
Firmware feature reports, sysfs file sizes, interrupt decoding, and userspace ROCCAT event consumers all depend on these layouts.

## Risks
Several event comments define non-linear encodings, especially CPI values. Off-by-one profile ranges are a recurring risk because firmware events use 1-5 while internal arrays use 0-4.

## Test/Build Signals
Build checks use of constants and structs. Runtime validation should compare profile report sizes and event values against hardware reports.
