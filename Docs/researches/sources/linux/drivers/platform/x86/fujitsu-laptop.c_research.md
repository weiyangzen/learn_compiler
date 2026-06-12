# Research: sources/linux/drivers/platform/x86/fujitsu-laptop.c

## Purpose
This driver supports Fujitsu laptop extras across two ACPI devices: `FUJ02B1` for vendor brightness control and `FUJ02E3` for hotkeys, LEDs, platform status attributes, and battery charge threshold support.

## Important APIs/data structures
`struct fujitsu_bl` tracks brightness device state. `struct fujitsu_laptop` tracks input, platform device, FIFO-backed hotkey releases, flags, and charge-control support. `call_fext_func()` is the central wrapper for the `FUNC` ACPI method. Several LED callbacks control logo, keyboard, radio, and eco LEDs.

## Control flow
Module init registers the brightness, platform, and laptop platform drivers. Brightness probe only binds when ACPI video chooses vendor backlight, sets up input and backlight, and installs notify handling. Laptop probe initializes FIFO state, discards stale firmware hotkey entries, queries supported flags, syncs backlight power if relevant, registers input, LEDs, platform sysfs attributes, notify handler, and optional ACPI battery charge-control hook. Notifications process firmware button ring-buffer entries and softkey flags, reporting sparse-keymap input events.

## Dependencies
It depends on ACPI platform devices, ACPI video backlight arbitration, input sparse keymap, kfifo, LED class, platform sysfs, power_supply ACPI battery hooks, and DMI keymap overrides.

## Integration points
It exposes a `fujitsu-laptop` backlight, Fujitsu hotkey input device, LED class devices such as `fujitsu::logolamp`, platform attributes for lid/dock/radios, and a battery `charge_control_end_threshold` attribute when supported.

## Risks
Global `fext` and `fujitsu_bl` mean multiple FUJ02E3/FUJ02B1 devices are not fully isolated. ACPI `FUNC` return codes vary by model, so unsupported commands must be treated carefully. Brightness adjustment can be disabled or forced through module parameters.

## Test/build signals
Runtime signals are successful registration of all three platform drivers, input events for hotkeys, correct vendor backlight updates, optional LED devices only when firmware reports support, and battery charge threshold reads/writes on supported systems.
