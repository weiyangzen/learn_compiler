# Research: sources/linux/drivers/hid/hid-asus.c

## Purpose

`hid-asus.c` is a broad ASUS HID support driver for notebook keyboards, gaming keyboards, detachable tablet docks, touchpads, ROG Ally controls, keyboard backlight control, Fn lock synchronization, selected battery reporting, and descriptor quirks. It centralizes many vendor-specific report fixes and event translations that generic HID cannot infer from ASUS descriptors.

## Important APIs/Data Structures

- `struct asus_drvdata` stores quirks, the active HID device, main and auxiliary input devices, touchpad geometry, optional keyboard-backlight listener, optional power-supply battery, cached battery state, and Fn-lock work.
- `struct asus_touchpad_info` describes model-specific touchpad dimensions, resolution, contact size, contact count, and raw report size.
- Quirk bits such as `QUIRK_FIX_NOTEBOOK_REPORT`, `QUIRK_IS_MULTITOUCH`, `QUIRK_T100_KEYBOARD`, `QUIRK_ROG_NKEY_KEYBOARD`, `QUIRK_ROG_ALLY_XPAD`, and `QUIRK_HID_FN_LOCK` steer parsing, report filtering, input mapping, and initialization.
- ASUS feature reports use IDs such as `FEATURE_KBD_REPORT_ID`, `FEATURE_REPORT_ID`, `INPUT_REPORT_ID`, and `BATTERY_REPORT_ID`.

## Control Flow

Probe allocates driver data, derives quirks from the device ID and product name, selects touchpad geometry for I2C, T100, T100CHI, T90CHI, or Medion devices, configures HID core quirks, registers battery support for T100CHI/T90CHI, parses reports, detects ASUS vendor applications, starts the HID hardware, performs keyboard handshakes for known feature report IDs, optionally registers a keyboard-backlight listener, and starts multitouch for touchpad devices. Raw events handle battery notifications, custom multitouch reports, Medion special events, ROG N-key noise filtering, fan-control forwarding to ASUS WMI, and Claymore sleep-packet suppression. Input mapping remaps ASUS vendor usages and Microsoft-vendor usages to Linux keys while suppressing bogus or dummy usages. Report fixup adjusts known broken descriptors for notebook, T100/T200, T100CHI/T90CHI, G752, and ROG N-key keyboards.

## Dependencies

The driver depends on HID core, USB interface inspection, ACPI/DMI matching, the multitouch input helper API, `power_supply`, LED/backlight listener hooks from `asus-wmi`, workqueues, and platform WMI calls such as `asus_wmi_evaluate_method`, `asus_hid_register_listener`, `asus_hid_event`, and ROG Ally MCU power helpers. It imports the `ASUS_WMI` namespace.

## Integration Points

The HID ID table covers ASUS I2C devices, ASUS USB keyboards and docks, Bluetooth T100CHI keyboards, Medion/ITE devices, and selected generic HID groups. It integrates with input by creating keyboard or touchpad devices, with `power_supply` for detachable keyboard batteries, with ASUS WMI for keyboard brightness and fan/Fn behavior, and with HID PM through `resume` and `reset_resume`.

## Risks

The file contains many model-specific offsets and descriptor sizes, so small firmware descriptor changes can bypass a fix or corrupt the wrong bytes. Raw-event handlers filter packets by byte patterns and report IDs, which is effective but fragile. Battery querying rate-limits through `jiffies` and raw reports; failures surface as missing power data. ROG fan-control forwarding intentionally falls back to userspace on WMI failure, so behavior depends on platform WMI availability. Several paths warn and continue after initialization failures, which preserves input but can hide missing backlight or feature support.

## Test/Build Signals

The driver builds as a HID module through `module_hid_driver(asus_driver)` and provides `MODULE_DEVICE_TABLE(hid, asus_devices)`. Compile coverage should include HID, USB, DMI, ACPI, input multitouch, power-supply, LEDs, and ASUS WMI namespace support. Runtime validation should cover descriptor parsing on each quirk family, key remapping, ROG noise suppression, Fn-lock toggling, keyboard backlight listener callbacks, detachable keyboard battery reads, multitouch slot reporting, suspend/resume backlight restore, and reset-resume multitouch restart.
