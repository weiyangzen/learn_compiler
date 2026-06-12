# Research: sources/linux/drivers/platform/x86/lenovo/ideapad-laptop.c

## Purpose
This ACPI platform driver implements Lenovo IdeaPad laptop extras: hotkeys, rfkill, touchpad control, camera power, fan/conservation/USB charging sysfs controls, backlight, keyboard backlight LED, Fn-lock LED, platform profile via DYTC, battery charge-type extensions, WMI event handling, and an exported notifier used by Yoga mode control.

## Important APIs/data structures
`struct ideapad_private` is the central per-device state, containing ACPI handle, platform device, input/backlight/rfkill/LED/platform-profile/debugfs state, feature flags, and synchronization data. `struct ideapad_dytc_priv` stores DYTC/platform-profile state, and `struct ideapad_rfk_priv` wraps rfkill devices. Exported notifier APIs are `ideapad_laptop_register_notifier()`, `ideapad_laptop_unregister_notifier()`, and `ideapad_laptop_call_notifier()`.

## Control flow
`ideapad_laptop_init()` registers optional WMI support and the ACPI platform driver. `ideapad_acpi_add()` allocates private state, evaluates ACPI feature methods, initializes shared state, sysfs/debugfs, input, rfkill, backlight, LEDs, DYTC profile, battery hook, WMI notifier paths, and ACPI notify handling. ACPI and WMI notifications dispatch hotkeys, sync rfkill/touchpad/backlight/keyboard-backlight state, update Fn-lock LED, and trigger YMC notifier events. Remove reverses registered resources and shared state; resume refreshes hardware-facing state.

## Dependencies
The driver depends on ACPI, ACPI battery, power supply, RFKILL, input sparse keymap, backlight, LED class, platform profile, debugfs, DMI quirks, WMI when enabled, serio/i8042 control, and `ideapad-laptop.h`.

## Integration points
It binds to ACPI `VPC2004` and WMI GUID contexts when ACPI WMI is enabled. It exports the `IDEAPAD_LAPTOP` namespace notifier for Lenovo YMC. It extends battery power supplies with charge-type properties, registers an input device for hotkeys, rfkill devices for WLAN/Bluetooth/3G, a backlight device when needed, and LED class devices for keyboard/Fn-lock lighting.

## Risks
The driver carries many DMI and module-parameter quirks because Lenovo firmware behavior varies widely. ACPI EC command paths have polling/timeouts and can fail independently of the platform driver. Multiple control paths can manage touchpad, rfkill, and brightness, so feature detection and visibility gating are important. DYTC v4 support is allow-listed unless explicitly overridden.

## Test/build signals
Build requires the Kconfig dependencies selected by `IDEAPAD_LAPTOP` and optional WMI sections when ACPI WMI is enabled. Runtime signals include sysfs attributes gated by `ideapad_is_visible()`, debugfs status/config files, input events for hotkeys, rfkill devices, platform profile choices, battery charge-type properties, and notifier events for YMC.
