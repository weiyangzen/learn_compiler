# Research: sources/linux/drivers/platform/x86/system76_acpi.c

## Purpose

`system76_acpi.c` implements a platform ACPI driver for System76 machines exposing ACPI HID `17761776`. It turns firmware methods into Linux-visible airplane-mode LEDs, keyboard-backlight controls, RGB keyboard color control, hotkey input events, hwmon fan/temperature readings, and ACPI battery charge-threshold sysfs attributes when open EC firmware is present.

## Important APIs/Data Structures

- `struct system76_data` is the driver state. It stores the ACPI companion, two `led_classdev` instances, keyboard LED cached brightness/color state, optional hwmon object data (`NFAN`, `NTMP`), an input device, and feature flags such as `has_open_ec` and `kbled_type`.
- `enum kbled_type` distinguishes no keyboard LED, white-only keyboard LED, and RGB keyboard LED firmware support.
- `system76_get`, `system76_get_index`, `system76_get_object`, and `system76_set` are the core ACPI method wrappers for integer reads, indexed reads, package/object reads, and integer writes.
- Battery extension attributes are implemented with `charge_control_start_threshold` and `charge_control_end_threshold`, backed by EC methods `GBCT` and `SBCT` through `ec_get_handle()`.
- LED APIs expose `system76_acpi::airplane` through `GAPL`/`SAPL` and `system76_acpi::kbd_backlight` through either new methods (`GKBK`, `GKBB`, `SKBB`, `SKBC`) or legacy methods (`GKBL`, `SKBL`, `SKBC`).
- `thermal_chip_info`, `thermal_channel_info`, and `thermal_ops` expose up to eight fan, PWM, and temperature channels through hwmon using indexed ACPI calls `GFAN` and `GTMP`.
- `system76_battery_hook` registers with the ACPI battery subsystem and adds threshold groups to `BAT0` only.

## Control Flow

Module loading is handled by `module_platform_driver(system76_driver)`. During `system76_probe`, the driver allocates `struct system76_data`, stores it as platform data, and calls firmware `INIT`. It registers the airplane LED unconditionally, detects the keyboard LED protocol, optionally attaches the RGB color sysfs group, then registers the keyboard LED when firmware reports support.

The probe path creates an input device named `System76 ACPI Hotkeys`, enables `KEY_SCREENLOCK`, and installs an ACPI device notify handler. If method `NFAN` is present, the driver treats the machine as open EC capable: it reads fan and temperature name packages via `NFAN`/`NTMP`, registers an hwmon device, and registers the battery threshold hook.

ACPI notifications drive `system76_notify`. Events `0x80` through `0x84` update keyboard-backlight state, toggle brightness, step brightness down/up, or cycle RGB colors. Event `0x85` emits a screen-lock key press and release. Remove reverses open EC setup, unregisters battery hooks, frees ACPI object packages, removes the notify handler, and calls firmware `FINI`.

## Dependencies

The file depends on ACPI evaluation, the EC handle provider, Linux LED class devices, input core, hwmon, platform devices, sysfs, power-supply battery hooks, and ACPI battery infrastructure. Firmware method names are hard-coded and form the main hardware contract.

## Integration Points

- ACPI platform matching uses HID `17761776`.
- LED class integration exposes airplane mode and keyboard-backlight devices.
- Sysfs integration adds RGB keyboard color under the keyboard LED device and battery threshold files under the ACPI battery power supply.
- Hwmon integration exposes fan speed, PWM value, and temperature channels when open EC fan/temp name packages are available.
- Input integration reports screen-lock hotkeys and sends LED hardware-change notifications for keyboard brightness.

## Risks

- `system76_name` checks `index <= obj->package.count`; indexes equal to `count` would address past the package array, so package boundary handling is sensitive.
- Keyboard brightness reads are cached for `kb_led_get`, so user-visible state depends on notification paths and writes keeping the cache synchronized.
- `system76_set` returns `-1` rather than a conventional errno, which can blur failure causes at callers.
- ACPI object packages from `NFAN`/`NTMP` are manually freed; error paths and remove paths must remain aligned to avoid leaks or double frees.
- Battery threshold support assumes only `BAT0` is supported.

## Test/Build Signals

Build coverage requires `CONFIG_ACPI`, LED, input, hwmon, platform device, power supply, and ACPI battery hook support. Runtime signals include successful platform binding to `17761776`, firmware `INIT`/`FINI` calls, registration of `system76_acpi::airplane`, optional `system76_acpi::kbd_backlight`, optional hwmon device `system76_acpi`, `BAT0` threshold sysfs files, and ACPI notification behavior for events `0x80`-`0x85`.
