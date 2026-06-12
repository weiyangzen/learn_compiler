# Research: sources/linux/drivers/power/supply/pm8916_lbc.c

## Purpose
This file implements the Qualcomm PM8916 linear battery charger (LBC) driver. It exposes a USB charger power_supply, configures safe and requested charge voltage/current limits, reports USB online state, and mirrors VBUS presence to extcon.

## Important APIs/Data Structures
`struct pm8916_lbc_charger` stores the device, extcon device, charger power_supply, battery-info pointer, parent regmap, four peripheral base addresses, online state, and safe/current charge voltage/current limits. `pm8916_lbc_charger_psy_desc` defines the USB power_supply with `ONLINE`, `CONSTANT_CHARGE_VOLTAGE_MAX`, and writable `CONSTANT_CHARGE_CURRENT`.

The driver indexes four hardware blocks with `LBC_CHGR`, `LBC_BAT_IF`, `LBC_USB`, and `LBC_MISC`. Configuration helpers include `pm8916_lbc_charger_probe_dt()` for safe limits and timeout policy, and `pm8916_lbc_charger_configure()` for programming max voltage/current and enabling charging/post-charge.

## Control Flow
Probe allocates state, obtains the parent regmap, reads exactly four `reg` base addresses, verifies each peripheral type, checks charger option state, parses required safe voltage/current device properties, registers the charger power_supply, reads monitored battery info, allocates/registers an extcon device, requests the `usb_vbus` IRQ, initializes online state from real-time status, sets the charge voltage max from battery design voltage, and configures charging.

Property reads return cached online state and configured charge limits. Setting `CONSTANT_CHARGE_CURRENT` updates the cached max current and reruns charger configuration. The VBUS IRQ reads USB real-time status, updates cached online state, updates extcon `EXTCON_USB`, and calls `power_supply_changed()`.

## Dependencies
The driver depends on the PM8916 parent regmap, device-tree `reg`, required `qcom,fast-charge-safe-voltage` and `qcom,fast-charge-safe-current` properties, monitored battery info, platform IRQ named `usb_vbus`, power_supply, and extcon provider APIs.

## Integration Points
It exposes the charger as `pm8916-lbc-chgr`, uses common battery-info parsing for battery design voltage, reports VBUS to extcon consumers as `EXTCON_USB`, and can supply a battery power_supply through normal power_supply relationships if firmware/device tree describes them.

## Risks
Probe logs an external charger condition but does not immediately return the `dev_err_probe()` value, so systems using an external charger may continue through later setup. The charge-current clamp code computes the register selector from `chg->charge_current_max` after calculating a clamped temporary value, which makes correctness sensitive to the earlier `min()` assignment. Required safe-limit properties are hard failures. Incorrect ordering or count of `reg` entries prevents probe.

## Test/Build Signals
Build with extcon, regmap, and power_supply support. Runtime signals include four correct peripheral type reads, power_supply and extcon registration, USB online state matching `INT_RT_STS`, VBUS IRQs producing extcon and power_supply changes, safe/max voltage and current registers programmed to expected selectors, and writable current limit sysfs causing a reconfiguration.
