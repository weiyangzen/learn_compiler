# Research: sources/linux/drivers/input/keyboard/ipaq-micro-keys.c

## Purpose
Input subdevice for iPAQ H3600 Atmel microcontroller keys. It converts key messages from the parent `ipaq-micro` MFD device into Linux input key events.

## Important APIs and Data Structures
`struct ipaq_micro_keys` stores the parent microcontroller object, input device, and mutable keycode table. `micro_keycodes` maps controller key numbers to nine fixed `KEY_*` codes.

## Control Flow
Probe retrieves the parent `ipaq_micro`, allocates input, copies the keycode table, sets EV_KEY capabilities, and registers input. Input open installs `micro_key_receive()` into the parent under the micro spinlock; close clears it. The receive callback decodes bit 7 as down/up and low 7 bits as key index, then reports and syncs valid events. Suspend stops receiving; resume restarts only if the input device is open.

## Dependencies
Depends on the `ipaq-micro` MFD parent, platform device registration, input core, and spinlock-protected callback fields in the parent object.

## Integration Points
Platform driver name `ipaq-micro-keys`. It is not a standalone bus client; its data path is the parent's `key` and `key_data` callback slots.

## Risks
The key index check uses the full array size while controller numbering comments start at 1, so index 0 maps to `KEY_RECORD`. Any mismatch in parent message format produces wrong keys. Open/close races are controlled by the parent spinlock.

## Test and Build Signals
Runtime signals include successful parent drvdata lookup, input registration, callback installation only while open, and correct press/release events for the nine fixed buttons across suspend/resume.
