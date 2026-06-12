# Research: sources/linux/drivers/power/supply/apm_power.c

## Purpose

`apm_power.c` bridges Linux power-supply battery devices to the legacy APM emulation interface. It chooses a main battery, derives APM AC line status, battery status/flag, percentage, and remaining time, and installs itself as `apm_get_power_status`.

## Important APIs and Data Structures

- `main_battery` caches the selected `struct power_supply`.
- `apm_mutex` serializes battery selection and status calculation.
- `enum apm_source` selects energy, charge, or voltage as the basis for fallback calculations.
- `struct find_bat_param` tracks candidate batteries and their full charge/energy values while scanning power supplies.
- `PSY_PROP`, `_MPSY_PROP`, and `MPSY_PROP` are small wrappers around `power_supply_get_property()`.
- `apm_battery_apm_get_power_status()` is the installed APM callback.

## Control Flow

Module init logs a message and sets the global `apm_get_power_status` function pointer to `apm_battery_apm_get_power_status()`. Module exit clears the pointer if it still points to this driver.

Each APM status request takes `apm_mutex`, calls `find_main_battery()`, and returns early if no power supply is found. Main battery selection scans all power supplies. A battery marked `desc->use_for_apm` wins immediately; otherwise the driver picks the battery with the highest charge-full/full-design or energy-full/full-design value, resolving mixed charge/energy candidates with voltage design data where available.

Status is read from `POWER_SUPPLY_PROP_STATUS`, defaulting to unknown on failure. AC line state is inferred as online for charging, not-charging, or full, and offline otherwise.

Capacity is read directly from `POWER_SUPPLY_PROP_CAPACITY` when available. If missing, the driver calculates percentage from energy, then charge, then voltage, using full/empty/design/current properties and clamping the result to 0 through 100.

Battery status maps charging to `APM_BATTERY_STATUS_CHARGING`; otherwise it maps capacity above 50 to high, above 5 to low, and the rest to critical. Remaining time is reported in minutes. It prefers `TIME_TO_FULL_AVG/NOW` while charging and `TIME_TO_EMPTY_AVG/NOW` otherwise; if unavailable, it estimates time from average or instantaneous current and energy/charge/voltage deltas.

## Dependencies

- Kconfig requires `APM_EMULATION`.
- Linux power-supply core, including `power_supply_for_each_psy()` and property access.
- Legacy `linux/apm-emulation.h` global callback and `struct apm_power_info`.

## Integration Points

- Does not register its own power supply; it is an adapter from existing power supplies to APM.
- Honors `power_supply_desc.use_for_apm` when a battery driver explicitly marks itself as the APM source.
- Reads many optional power-supply properties, so it can work with batteries that expose capacity directly or only energy/charge/voltage primitives.

## Risks

- Main battery is reselected on every status request, which keeps discovery fresh but makes behavior dependent on current registration order when no strong capacity data exists.
- Fallback calculations assume property units are mutually compatible and current sign conventions match power-supply expectations.
- In `do_calculate_time()`, some fallback design properties use `POWER_SUPPLY_PROP_CHARGE_EMPTY` where an energy empty design property might be expected; this should be treated carefully before reusing the logic.
- If capacity cannot be calculated, later status thresholds may operate on `-1`.
- The module writes a global APM callback pointer and only clears it on exit if unchanged, so coexistence depends on that convention.

## Test and Build Signals

- Built by `obj-$(CONFIG_APM_POWER) += apm_power.o`.
- Kconfig `APM_POWER` depends on `APM_EMULATION`.
- Compile smoke needs power-supply and APM emulation enabled.
- Runtime validation can use mock/test power supplies to cover explicit `use_for_apm`, charge-based selection, energy-based selection, capacity fallback calculations, charging/discharging time estimates, missing-property behavior, and module unload callback cleanup.
