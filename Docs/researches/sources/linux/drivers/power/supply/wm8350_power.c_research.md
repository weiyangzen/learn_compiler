# Research: sources/linux/drivers/power/supply/wm8350_power.c

## Purpose
This platform driver exposes WM8350 PMIC AC, USB, and battery power supplies and configures the on-chip battery charger from a charger policy.

## Important APIs and Data Structures
- `wm8350_ac_desc`, `wm8350_usb_desc`, and `wm8350_battery_desc` define three supplies with online/voltage and battery status/health/charge-type properties.
- `wm8350_get_supplies()` interprets PMIC state-machine and override registers to decide active supply sources.
- `struct wm8350_charger_policy` supplies charge voltage/current, USB current, trickle current, end-of-charge current, and timeout settings.
- `wm8350_charger_handler()` handles charger and external supply IRQs.

## Control Flow
Probe registers AC, battery, and USB supplies, creates a read-only `charger_state` sysfs attribute, registers charger/supply IRQs, configures charger registers from the policy, and enables charging if configuration succeeds. Property callbacks read AUXADC channels and PMIC registers. Charger IRQs log faults, notify battery or all supplies on state changes, reconfigure charger when external USB/wall feedback changes, and enable fast charging when ready. Remove frees charger IRQs and removes the sysfs attribute.

## Dependencies
The driver depends on WM8350 MFD core, supply and comparator definitions, AUXADC access, PMIC IRQ helpers, platform data stored in `wm8350->power.policy`, and power-supply core support.

## Integration Points
It binds as platform driver `wm8350-power` and uses the parent platform data/driver data for all PMIC access. Userspace receives standard power-supply devices `wm8350-ac`, `wm8350-usb`, and `wm8350-battery`, plus the driver-specific `charger_state` attribute on the platform device.

## Risks
`wm8350_init_charger()` return value is ignored in probe, so IRQ registration failure may not abort driver initialization. Charger configuration requires a non-NULL policy; missing policy logs a warning and leaves charging disabled. Supply selection logic depends on several override bits and may be difficult to validate without hardware.

## Test and Build Signals
Build requires WM8350 MFD and power-supply APIs. Runtime validation should include charger policy programming, all IRQ registration/error paths, AC/USB/battery online transitions, `charger_state` output, fast-charge-ready handling, and remove-time IRQ cleanup.
