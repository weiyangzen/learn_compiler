# Research: sources/linux/drivers/platform/x86/dell/dell-laptop.c

## Purpose
`dell-laptop.c` implements Dell laptop extras: rfkill, optional vendor backlight, touchpad LED, keyboard backlight LED and sysfs controls, mute/micmute LEDs, debugfs rfkill diagnostics, and ACPI battery charge-control extensions. It uses the Dell SMBIOS calling interface for firmware operations.

## Important APIs/Data Structures
`struct quirk_entry` captures DMI quirks for touchpad LED and keyboard backlight behavior. `struct kbd_info` and `struct kbd_state` model SMBIOS keyboard illumination capabilities and state. `battery_modes[]` maps Dell charge-mode tokens to `power_supply_charge_type`. Key APIs include `dell_smbios_find_token()`, `dell_send_request()`, `dell_laptop_register_notifier()`, rfkill ops, LED class devices, ACPI battery hooks, backlight ops, debugfs, and optional `dell-rbtn` notifier symbols.

## Control Flow
`dell_init()` runs as a late initcall so static `dell-rbtn` init can precede it. It DMI-checks for Dell laptops, applies quirks, registers a platform device, sets up rfkill through `dell_setup_rfkill()`, registers LEDs and battery hooks, creates debugfs, registers the Dell laptop notifier, and optionally registers a vendor backlight. Rfkill setup queries SMBIOS, allocates radios for installed WLAN/BT/WWAN, then prefers `dell-rbtn` notifications and falls back to an i8042 filter. Keyboard backlight initialization probes SMBIOS capability and token fallbacks, then LED operations read/write SMBIOS state under a mutex.

## Dependencies
The driver depends on DMI, Dell SMBIOS, ACPI battery/video, backlight, rfkill, LED class, power-supply, debugfs, i8042, and optional Dell WMI privacy helpers. It dynamically requests `dell-rbtn` notifier symbols when available.

## Integration Points
It integrates heavily with `dell-smbios-base.c` exports and optionally `dell-rbtn.c`. Userspace sees rfkill devices, `dell_backlight`, LED devices (`dell::kbd_backlight`, touchpad, mute, micmute), debugfs `dell_laptop/rfkill`, and extra sysfs attributes on BAT0 for charge types and thresholds.

## Risks
Firmware-token operations can affect platform radio, lighting, and battery charge behavior. The driver contains many model quirks and fallback paths, so regressions can be hardware-specific. Dynamic symbol use around `dell-rbtn` requires careful cleanup. Charge threshold setters clamp and adjust values, which may surprise userspace. The local source contains duplicate text/comment fragments and duplicate `CHARGE_END_MIN`, but these are less severe than compile-visible syntax issues.

## Test/Build Signals
Build requires `CONFIG_DELL_SMBIOS`, i8042, ACPI battery/video, LED, rfkill, and power-supply support. Runtime tests should cover rfkill registration and event updates, keyboard backlight brightness and sysfs attributes, battery hook addition/removal on BAT0, mute LED tokens, and backlight registration only when vendor backlight is selected.
