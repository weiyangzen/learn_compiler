# Research: sources/linux/drivers/platform/x86/acer-wmi.c

## Purpose
This driver provides Acer-family ACPI-WMI laptop extras, including wireless/Bluetooth/WWAN rfkill, mail LED, vendor backlight, hotkeys, keyboard-dock tablet mode, accelerometer events, Predator gaming turbo controls, platform profiles, and hwmon sensor/PWM support.

## Important APIs/data structures
The driver recognizes AMW0, WMID, WMID v2, and WMID gaming GUIDs plus `ACERWMID_EVENT_GUID`. `struct wmi_interface` stores the selected interface type, capability bitmask, saved state, and debugfs data. `struct quirk_entry` and DMI tables refine capabilities for specific Acer, Gateway, Packard Bell, and legacy non-Acer systems. Packed structures such as `event_return_value`, `func_input_params`, `wmid3_gds_*`, and `hotkey_function_type_aa` model firmware buffers. Capability bits gate subsystems: mail LED, wireless, Bluetooth, brightness, 3G, function mode, keyboard dock, turbo OC/LED/fan, platform profile, hwmon, and PWM.

## Control flow
Module init blacklists known dummy devices, finds DMI quirks, checks GUID availability, selects the WMI interface, decodes DMI type `0xAA` function data if present, discovers capabilities through WMID or AMW0 methods, applies quirks and command-line overrides, enables WMID function mode or EC raw mode when needed, sets up WMI event input/accelerometer devices, registers a platform driver/device, creates debugfs, and applies initial command-line states. The platform probe initializes enabled subsystems in order: mail LED, backlight, rfkill, platform profile, and hwmon. Event notification decodes 8-byte WMI event buffers, updates rfkill state, reports sparse-keymap hotkeys, refreshes accelerometer or dock mode, and handles gaming turbo/profile hotkeys. Exit removes input devices, debugfs, platform device/driver, and platform subsystems through remove paths.

## Dependencies
The file depends on ACPI WMI legacy APIs, ACPI EC, ACPI video backlight selection, DMI, i8042, input and sparse keymap, rfkill, LED class, backlight, platform profile, hwmon, debugfs, workqueues, fixed-point helpers, bitfield helpers, and managed platform-device infrastructure.

## Integration points
It is built under `CONFIG_ACER_WMI` and registers module aliases for key WMI GUIDs. It exposes input devices for hotkeys and accelerometer, rfkill devices named `acer-wireless`, `acer-bluetooth`, and `acer-threeg`, an LED `acer-wmi::mail`, an optional `acer-wmi` backlight, platform profile device `acer-wmi`, hwmon chip `acer`, and debugfs `acer-wmi/devices`.

## Risks
The driver carries extensive firmware quirks and multiple overlapping interfaces, so capability detection order is critical. Legacy WMI APIs return loosely typed ACPI objects, requiring strict buffer length/type checks to avoid misinterpreting firmware data. RF state can come from events or delayed polling depending on EC raw mode and event GUID availability. Vendor backlight must be disabled when ACPI video owns backlight control. Predator gaming paths encode status, fan IDs, sensor IDs, and profile values into bitfields; wrong quirk data can expose unsupported controls. Error unwinding must match platform probe initialization order.

## Test/build signals
Build requires `CONFIG_ACER_WMI` plus its Kconfig dependencies. Runtime signals include init logs, GUID detection, DMI quirk selection, input registration, WMI notify handler installation, rfkill devices, optional backlight/LED/debugfs/profile/hwmon nodes, successful suspend/resume state preservation, and warnings from invalid WMI buffer lengths or failed function-mode calls.
