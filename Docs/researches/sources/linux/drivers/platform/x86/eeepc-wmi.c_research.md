# Research: sources/linux/drivers/platform/x86/eeepc-wmi.c

## Purpose
This driver adapts the common Asus WMI framework for Eee PC WMI hotkeys and quirks, replacing the older `eeepc-laptop` ACPI path on systems without the legacy ATKD device enabled.

## Important APIs/data structures
`eeepc_wmi_keymap` maps Asus WMI event codes to Linux keys. `struct quirk_entry` instances describe model-specific behavior such as wireless hotplug, backlight power storage, and scalar brightness. `asus_wmi_driver` is the framework registration object.

## Control flow
Initialization calls `asus_wmi_register_driver()`. The Asus WMI framework invokes the local probe, which refuses to load if legacy `ASUS010` ATKD is present. Quirk detection starts with defaults, applies the `hotplug_wireless` module parameter, checks DMI matches, and parses ET2012 OEM strings for subtype-specific brightness quirks. The key filter converts T101MT Home press/hold/release sequences into proper press and release events while ignoring hold repeats.

## Dependencies
It depends on `asus-wmi.h`, ACPI/WMI, DMI, backlight constants, input sparse keymaps, and the Asus WMI core.

## Integration points
The file registers an Asus WMI driver named `eeepc-wmi`, event GUID `ABBC0F72-8EA1-11D1-00A0-C90629100000`, and input name `"Eee PC WMI hotkeys"`.

## Risks
Incorrect ACPI OSI settings can expose both WMI and legacy ATKD devices; this driver intentionally returns `-EBUSY` in that case. Quirk selection for ET2012 depends on OEM string layout.

## Test/build signals
Build requires the Asus WMI framework. Runtime signals are successful registration without `ASUS010`, correct DMI quirk assignment, and clean Home key press/release behavior.
