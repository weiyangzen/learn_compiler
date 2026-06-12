# Research: sources/linux/drivers/hid/hid-roccat-ryos.c

## Purpose
This driver supports ROCCAT Ryos MK, Ryos MK Glow, and Ryos MK Pro keyboards. It exposes many common2 binary sysfs reports for key maps, lighting, macro data, reset/control, talk, and info, and forwards special report-number-3 events to userspace.

## Important APIs/Data Structures
File-local `struct ryos_report_special` is the interrupt payload forwarded through the ROCCAT char device. Common2 macro-generated attributes include `keys_primary`, `keys_function`, `keys_macro`, `keys_thumbster`, `keys_extra`, `keys_easyzone`, `key_mask`, `light`, `macro`, `stored_lights`, `custom_lights`, `light_macro`, and others. State uses `struct roccat_common2_device`.

## Control Flow
Module init registers the `ryos` class, then the HID driver. Probe parses and starts HID, then `ryos_init_specials()` binds only to protocol 0, initializes common2 state, and registers a ROCCAT char device. Raw events ignore other protocols and non-special report numbers; matching data is forwarded unchanged to `roccat_report_event()`.

## Dependencies
The file depends on HID, USB, common2 sysfs macro helpers, ROCCAT char-device APIs, and IDs from `hid-ids.h`.

## Integration Points
Generic HID handles normal keyboard input. The class-backed sysfs interface gives userspace direct access to firmware configuration reports, and the char device receives special key notifications.

## Risks
Raw-event handling reads `data[0]` without a size guard. Forwarding unparsed special data means userspace ABI is tightly tied to firmware report layout. Large lighting and macro binary attributes require exact common2 transfer sizing.

## Test/Build Signals
Build validates all macro-generated attributes and class registration. Runtime testing should verify sysfs binary access and special report forwarding on all three matched models.
