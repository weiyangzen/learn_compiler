# Research: sources/linux/drivers/power/supply/ab8500_bmdata.c

## Purpose

This file provides default AB8500 battery-management data and device-tree battery-info fallback handling. It defines the global `ab8500_bm_data` consumed by the AB8500 subdrivers and fills missing `power_supply_battery_info` fields with conservative defaults.

## Important APIs/Data Structures

- `ocv_cap_tbl` maps open-circuit voltage in microvolts to capacity percentages for a default battery profile.
- `temp_to_batres_tbl_thermistor` maps temperature to internal-resistance percentages for resistance compensation.
- `ab8500_maint_charg_table` defines two maintenance charging phases.
- `cap_levels`, `fg`, `ab8500_maxi_params`, and `chg` provide default capacity bands, fuel-gauge timing/thresholds, charger-current maximization, and charger electrical limits.
- The global `struct ab8500_bm_data ab8500_bm_data` aggregates those defaults for all AB8500 battery-management drivers.
- `ab8500_bm_of_probe()` and `ab8500_bm_of_remove()` acquire and release `power_supply_battery_info`.

## Control Flow

`ab8500_bm_of_probe()` calls `power_supply_get_battery_info()` and then patches missing fields in the returned battery-info structure. Defaults include design capacity, voltage min/max, constant charge current/voltage, termination current, maintenance-charge table, low/high temperature alert charge limits, factory internal resistance and resistance table, BTI identification resistance/tolerance, OCV table, temperature limits, and global hysteresis. `ab8500_bm_of_remove()` releases battery info through the power-supply core.

## Dependencies

The file depends on the power-supply battery-info APIs, OF battery data, exported symbols, and constants/types from `ab8500-bm.h`. The defaults are used by AB8500 battery temperature, fuel gauge, charger, and charge algorithm drivers.

## Integration Points

`ab8500_bm_data` is referenced directly by the AB8500 charge algorithm and battery temperature driver. The battery temperature driver uses BTI resistance defaults and temperature limits. The charge algorithm uses voltage/current limits, maintenance-charge tables, safety timers, hysteresis, capacity thresholds, and maximization settings. Other AB8500 battery-management files in the same Makefile group are expected to call the OF probe/remove helpers around power-supply registration.

## Risks

The global `ab8500_bm_data` is shared mutable state and is not instance-safe. Defaults may hide incomplete device-tree data and allow booting with generic battery assumptions that are not ideal for a specific pack. The code sets `charge_term_current_ua` when the field is nonzero, which is unusual for a "fill missing defaults" path and may overwrite a valid nonzero value. Since defaults drive charging limits and temperature behavior, incorrect units or missing DT data can affect battery safety margins.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_AB8500_BM` and export resolution for `ab8500_bm_data`, `ab8500_bm_of_probe()`, and `ab8500_bm_of_remove()`. Runtime signals include successful battery-info retrieval, sane fallback values in sysfs-observed charging behavior, maintenance charging using the two default phases when DT lacks one, and no leaks after `power_supply_put_battery_info()`.
