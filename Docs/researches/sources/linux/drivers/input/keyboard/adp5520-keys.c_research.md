# Research: sources/linux/drivers/input/keyboard/adp5520-keys.c

## Purpose
This file implements keypad support for Analog Devices ADP5520 PMIC MFD devices. It receives keypad press/release notifications from the parent MFD, reads interrupt status registers, and reports mapped key events.

## Important APIs and Data Structures
- `struct adp5520_keys` stores the input device, notifier block, parent MFD device pointer, and keycode array.
- `adp5520_keys_report_event()` reports all keycodes whose bits are set in a keymask with a supplied pressed/released value.
- `adp5520_keys_notifier()` handles `ADP5520_KP_INT` and `ADP5520_KR_INT`, reading low/high status registers twice to clear and combine events.
- `adp5520_keys_probe()` consumes `struct adp5520_keys_platform_data`, configures input capabilities and PMIC keypad/GPIO bits, and registers the notifier.

## Control Flow
Probe verifies the platform device ID is `ID_ADP5520`, requires platform data and row/column masks, allocates input state, copies the keymap, advertises key and optional repeat capabilities, registers the input device, configures GPIO/keypad mode and pullups on the parent PMIC, then registers a notifier for press and release interrupts. On notification, status registers are read twice, key bits are combined, events are reported, and input is synchronized. Remove unregisters the notifier.

## Dependencies
The driver depends on platform devices, input core, the ADP5520 MFD API (`adp5520_read`, `adp5520_set_bits`, notifier registration), and platform data from `<linux/mfd/adp5520.h>`. Kconfig requires `PMIC_ADP5520`.

## Integration Points
It registers as platform driver `adp5520-keys` and aliases `platform:adp5520-keys`. It depends on its parent MFD device for register access and interrupt notification. The platform data keymap defines the Linux keycodes exported by the input device.

## Risks
The driver is platform-data based rather than firmware-property based, so missing or invalid platform data prevents probe. Register write errors are OR-combined, which loses the first exact failing operation. Notifier callbacks do not check individual `adp5520_read()` return codes. Keymask width assumes ADP5520 key limits from the MFD header.

## Test and Build Signals
Build requires `CONFIG_KEYBOARD_ADP5520` and the ADP5520 PMIC support. Runtime tests should validate probe rejection for wrong IDs/missing masks, press and release notifier paths, row/column configuration writes, repeat capability, and correct keymap reporting.
