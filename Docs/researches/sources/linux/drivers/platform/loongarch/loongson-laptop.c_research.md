# Research: sources/linux/drivers/platform/loongarch/loongson-laptop.c

## Purpose
This driver provides ACPI-based hotkey, lid-switch, and backlight support for Loongson laptops and all-in-one systems. It registers an input device for extra buttons and optionally a platform backlight device.

## Important APIs/Data Structures
`struct generic_sub_driver` abstracts ACPI subdrivers with platform driver, handle, init, and notify callbacks. Global state includes `generic_inputdev`, `hotkey_handle`, `hotkey_keycode_map`, and backlight power state. ACPI helper `acpi_evalf()` wraps integer and void ACPI method calls with simple format strings.

## Control Flow
Module init checks ACPI and EC presence, enables SCI, allocates the input device, initializes the hotkey subdriver, registers input, and registers backlight if brightness methods exist. The hotkey platform probe stores the ACPI handle. `event_init()` reads keymap package `KMAP`, configures sparse keymap, and tells firmware whether the driver handles backlight events. ACPI notify decodes event type and scan code, looks up sparse keymap entries, updates switch values when needed, and reports input events. Backlight operations clamp requested brightness using EC min/max methods, set brightness, and toggle panel power when blanking changes. Resume refreshes backlight and lid state.

## Dependencies
The driver depends on ACPI EC, ACPI video backlight policy, input and sparse-keymap, backlight class, platform drivers, and Loongson firmware methods such as `KMAP`, `GSWS`, `VCBL`, `ECBG`, `ECBS`, `ECLL`, `ECSL`, and `\BLSW`.

## Integration Points
It binds ACPI HID `LOON0000` for hotkeys and requires an ACPI EC HID `PNP0C09`. Userspace consumes input events from the registered input device and brightness through the backlight class device named `loongson_laptop`.

## Risks
Several resource paths do not fully check return values, such as `backlight_device_register()` being ignored. `hotkey_map()` assumes the ACPI package entries have the expected nested shape and count within the fixed 64-entry array. Global singleton state means the driver is designed for one platform hotkey device.

## Test/Build Signals
Runtime validation includes EC detection, ACPI hotkey handle probe, KMAP parsing, input device registration, ACPI notify event reporting, lid status resume handling, and backlight read/write/power behavior when firmware methods are present.
