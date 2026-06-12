# Research: sources/linux/drivers/platform/x86/asus-laptop.c

## Purpose

`asus-laptop.c` is the legacy ASUS ACPI hotkey and platform feature driver for ATK0100/ATK0101 devices. It initializes ASUS ACPI hotkey firmware, exposes sysfs controls for wireless, display, LED, light sensor, and GPS features, registers input hotkeys, rfkill devices, optional backlight support, LED class devices, and Pegatron Lucid tablet accelerometer/rfkill support.

## Important APIs/Data Structures

- `struct asus_laptop` is the central per-device state for ACPI handle, platform device, input/backlight/LED/rfkill devices, DSDT info, wireless state, light sensor state, and Pegatron accelerometer data.
- `write_acpi_int_ret()`, `write_acpi_int()`, and `acpi_check_handle()` are generic ACPI method helpers.
- LED support is built around `struct asus_led`, `asus_led_init()`, and keyboard backlight helpers.
- Backlight support uses `asusbl_ops` with `asus_read_brightness()` and `asus_set_brightness()`.
- Sysfs attributes include `infos`, `wlan`, `bluetooth`, `wimax`, `wwan`, `display`, `ledd`, `ls_value`, `ls_level`, `ls_switch`, and `gps`.
- rfkill setup uses `asus_rfkill_setup()` for standard ACPI radios and `pega_rfkill_setup()` for Pegatron Lucid units.
- `asus_acpi_probe()` orchestrates all setup for ACPI-matched platform devices.

## Control Flow

Module init registers a helper platform driver and the ACPI-matched platform driver. Probe allocates `struct asus_laptop`, records the ACPI handle, applies DMI checks, calls `asus_acpi_init()` to run `INIT`, `BSTS`, and `CWAP`, sets requested initial wireless and lighting states, detects Pegatron Lucid support, creates the platform device and sysfs group, optionally registers backlight, input, LEDs, rfkill devices, Pegatron accelerometer/rfkill, and finally installs the ACPI notify handler.

ACPI notifications generate a netlink event and are normalized for brightness ranges. Brightness events update the backlight device when present; Pegatron orientation events emit a uevent; other events are reported through the sparse keymap input device. Sysfs stores parse integers and call the appropriate ACPI method. Remove reverses setup by removing the notify handler and unregistering backlight, rfkill, LED, input, accelerometer, and platform resources.

## Dependencies

The file depends on ACPI platform device matching, ACPI video backlight policy, input sparse keymap, backlight, LEDs, rfkill, DMI, proc-related headers, and standard kernel allocation/sysfs APIs. It uses many ASUS ACPI method names such as `INIT`, `CWAP`, `WLED`, `BLED`, `SPLV`, `GPLV`, `SDSP`, `ALSC`, `ALSL`, `SDON`, `SDOF`, and Pegatron-specific methods.

## Integration Points

User integration is through sysfs files on the created ASUS platform device, the input device named `Asus Laptop extra buttons`, LED class devices such as `asus::kbd_backlight`, rfkill devices for WLAN/Bluetooth/WWAN/WiMAX/GPS, and optional vendor backlight. Firmware integration is direct ACPI method evaluation under the ATKD hotkey device. ACPI notify integration handles hotkey events and brightness updates.

## Risks

The driver operates legacy firmware methods with many model-specific assumptions and limited validation. Some initial wireless module parameters default to enabling devices, so DMI exceptions such as L1400B are needed to avoid side effects. Cleanup has many optional resources; probe failure paths must remain aligned with setup order. `asus_laptop_get_info()` stores `asus->name` from firmware output and frees the ACPI buffer through `kfree(model)`, so buffer ownership assumptions matter. Direct ACPI method failures often log warnings but continue, which is useful for broad hardware support but can mask partial initialization.

## Test/Build Signals

Build coverage requires ACPI, input sparse keymap, LED class, rfkill, and backlight support. Runtime signals include successful binding to ATK0100/ATK0101, a populated platform sysfs group with visibility based on ACPI methods, hotkey input events, correct brightness handoff when vendor backlight is selected, rfkill devices for available radios, LED class devices for available methods, and clean remove/unload without dangling workqueue or input devices.
