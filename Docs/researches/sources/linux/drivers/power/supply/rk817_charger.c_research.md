# Research: sources/linux/drivers/power/supply/rk817_charger.c

## Purpose

This file implements battery fuel-gauge and charger reporting for the Rockchip RK817 PMIC. It exposes separate battery and USB charger power supplies, calibrates voltage/current ADC readings, configures charger voltage/current limits from battery info, tracks state-of-charge through the PMIC coulomb counter, persists capacity/SOC values in PMIC NVRAM-compatible registers, and refreshes values periodically.

## Important APIs/Data Structures

- `struct rk817_charger` is the main state object. It stores the parent `struct rk808`, both power supplies, plug and battery presence state, ADC calibration coefficients, SOC/full-charge capacity, immutable DT/battery-info values, cached measurement values, and a delayed monitor work item.
- `enum rk817_charge_status` maps hardware charge status values to power-supply status and charge type.
- `enum rk817_chg_cur` maps max charge current selectors, including the inverted highest selector for 500 mA.
- ADC conversion macros translate raw PMIC values to current, charge, and coulomb-counter register values.
- `rk817_bat_desc` and `rk817_chg_desc` expose the battery and charger supplies.

## Control Flow

`rk817_charger_probe()` locates the `charger` child node under the parent PMIC node, allocates state, reads board-specific sense resistor and sleep-current properties, registers battery and charger supplies, retrieves required battery info, initializes hardware through `rk817_battery_init()`, requests plug-in and plug-out IRQs, initializes delayed work, and schedules the first immediate reading.

`rk817_battery_init()` reads initial plug state, enables ADC functions, configures gauge behavior, calibrates voltage, writes relax/sleep thresholds, programs charge voltage/current and termination current from battery info with safety bounds, initializes full-charge/SOC state through `rk817_read_or_set_full_charge_on_boot()`, and programs USB input voltage/current limits.

`rk817_read_props()` is the periodic measurement path. It recalibrates if the PMIC reports updated calibration data, reads present charge, SOC, average voltage/current, charger output limits, battery presence, charge status, and charger input voltage, then calls `rk817_bat_calib_cap()` to correct SOC/coulomb-counter drift and persist NVRAM values.

Plug-in and plug-out IRQs update `plugged_in`, notify both supplies, reset charge calibration on insert, restore input limits after unplug, and force fresh property reads. Suspend cancels delayed work and resume restarts it immediately.

## Dependencies

- Parent RK808/RK817 MFD device and regmap definitions from `linux/mfd/rk808.h`.
- Power-supply battery info with valid design capacity, min/max voltage, constant charge voltage/current, termination current, and OCV table support.
- Device tree child node `charger` with `rockchip,resistor-sense-micro-ohms`, `rockchip,sleep-enter-current-microamp`, and `rockchip,sleep-filter-current-microamp`.
- Platform IRQ index 0 for plug-in and index 1 for plug-out.
- System workqueues for periodic monitoring.

## Integration Points

- Registers `rk817-battery` as a `POWER_SUPPLY_TYPE_BATTERY` and `rk817-charger` as a USB supply.
- Consumes battery information from the power-supply core and uses OCV-to-capacity lookup for first boot or long-off recovery.
- Uses PMIC NVRAM locations compatible with the BSP kernel for SOC and full-charge capacity persistence.
- Integrates with system PM by stopping the monitor work during suspend and restarting it after resume.

## Risks

- Several `regmap_read()` and `regmap_bulk_read()` calls in periodic paths do not check every return value before using cached/raw data, which can produce stale or invalid measurements on bus errors.
- SOC unit comments and sanity checks are subtle: SOC is intended as thousandths of a percent in many paths, but NVRAM clamping to `10000` looks inconsistent with the surrounding `100000` convention.
- Full-charge and SOC correction writes PMIC gauge registers; bad battery info or wrong sense-resistor DT values can skew coulomb-counter calibration.
- Charger voltage/current programming uses emergency logs if register writes fail but does not fail initialization after those writes.
- The charger USB type is hard-coded to DCP, which reflects known hardware but may be wrong on other RK817 designs.

## Test/Build Signals

- Build should cover RK808 MFD register definitions, unaligned helpers, power-supply battery info, and devm delayed work.
- Probe tests should verify failure on missing charger node, missing board current/resistor properties, missing battery info, and invalid battery-info ranges.
- Runtime hardware tests should check periodic 8-second updates, plug-in/out IRQ notifications, suspend/resume work behavior, full-charge calibration, NVRAM persistence across reboot, and `CHARGE_FULL` writes within the allowed capacity range.
