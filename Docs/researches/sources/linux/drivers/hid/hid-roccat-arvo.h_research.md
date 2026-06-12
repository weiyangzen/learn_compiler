# Research: sources/linux/drivers/hid/hid-roccat-arvo.h

## Purpose
This header captures ROCCAT Arvo keyboard protocol structures, command IDs, event masks, translated event format, and per-device state used by `hid-roccat-arvo.c`.

## Important APIs/Data Structures
Packed device reports include `struct arvo_mode_key`, `struct arvo_button`, `struct arvo_info`, `struct arvo_key_mask`, `struct arvo_actual_profile`, and `struct arvo_special_report`. `enum arvo_commands` maps the command IDs used in USB feature reports. `struct arvo_roccat_report` is the userspace event payload, and `struct arvo_device` stores char-device state, mutex, and active profile.

## Control Flow
The header has no executable flow. The C file fills command fields before writes, reads packed structures from feature reports, uses event masks to split button/action bits, and stores profile state in `struct arvo_device`.

## Dependencies
It depends only on Linux fixed-width type definitions and mutex declarations supplied by included kernel headers in the C file.

## Integration Points
The packed structures must match the Arvo firmware protocol and the payload size passed to `roccat_connect()`. Userspace tools consuming the ROCCAT char device depend on `struct arvo_roccat_report` layout.

## Risks
Protocol fields marked unknown are passed through or sized without semantic validation. A layout mismatch would corrupt USB feature writes or userspace event interpretation. Profile values use device range 1-5, while other ROCCAT drivers often use zero-based profile indexes.

## Test/Build Signals
Build catches struct name and enum usage. Runtime validation requires comparing sysfs binary sizes and event bytes against actual Arvo firmware behavior.
