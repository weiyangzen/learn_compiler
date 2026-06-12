# Research: sources/linux/drivers/platform/x86/asus-nb-wmi.c

## Purpose

`asus-nb-wmi.c` is the ASUS notebook WMI hotkey front-end. It defines notebook-specific quirks, DMI matching, WAPF/tablet-mode policy, PS/2 keyboard filtering, a WMI event keymap, and registers an `asus_wmi_driver` with the common ASUS WMI core.

## Important APIs/Data Structures

- Module parameters `wapf` and `tablet_mode_sw` override quirk-selected firmware behavior.
- Global `quirks` points to the active `struct quirk_entry`, and `atkbd_reports_vol_keys` tracks whether volume keys are already reported by the keyboard controller.
- `asus_i8042_filter()` observes i8042 scan codes to suppress duplicate WMI volume handling and optionally consumes problematic E1 extended codes.
- Multiple static `quirk_entry` instances describe model-specific behavior such as WAPF value, backlight method, display toggle suppression, tablet switch mode, ignored fan reporting, or WLAN-key remapping.
- `asus_quirks[]` is the DMI match table.
- `asus_nb_wmi_keymap[]` maps ASUS WMI event codes to Linux input key codes or ignores notifications.
- `asus_nb_wmi_driver` is the registration object passed to `asus_wmi_register_driver()`.

## Control Flow

Module init calls `asus_wmi_register_driver()`. During common ASUS WMI setup, `asus_nb_wmi_quirks()` selects the default unknown quirk, runs the DMI table, stores the resulting quirks in the common driver, sets panel power, and applies module parameter overrides. The common ASUS WMI layer uses the provided keymap, key filter, and i8042 filter for event processing.

The i8042 filter watches non-AUX keyboard data. On selected models it consumes E1 extended sequences. It also records when E0 volume scan codes are seen, allowing `asus_nb_wmi_key_filter()` to ignore duplicate WMI volume events. The key filter also delegates brightness events to ACPI video when appropriate and remaps WLAN-console events through quirk-provided `key_wlan_event` values.

## Dependencies

The file depends on the common local `asus-wmi.h` interface, input sparse keymap definitions, DMI, i8042 filtering, ACPI video brightness handling, and the WMI event GUID `0B3CBB35-E3C2-45ED-91C2-4C5A6D195D1C`.

## Integration Points

The direct integration point is `asus_wmi_register_driver()` and the `struct asus_wmi_driver` callbacks consumed by the common ASUS WMI core. Hardware/model integration is through DMI quirk matching and i8042 scan-code observation. User-visible integration is the input device named `Asus WMI hotkeys` and the behavior changes caused by quirk-selected WAPF/tablet-mode settings.

## Risks

The DMI table is large and model-specific; missing or overly broad matches can lead to wrong WAPF, tablet mode, or key remapping behavior. Duplicate key suppression depends on observing PS/2 scan codes before WMI events, so ordering differences can affect behavior. Module parameter overrides mutate the active quirk entry globally, which is intentional for one driver instance but not per-device. Several WMI events are ignored because other subsystems report them; incorrect handling can cause duplicate or missing hotkey events.

## Test/Build Signals

Build coverage requires the common ASUS WMI driver interface, input, DMI, i8042, and ACPI video support. Runtime signals include successful WMI alias matching, DMI identification logs for known models, correct WAPF/tablet-mode quirk values, no duplicate brightness or volume events when ACPI video or atkbd handles them, and expected key events from the `Asus WMI hotkeys` input device.
