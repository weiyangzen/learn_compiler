# Research: sources/linux/drivers/opp/ti-opp-supply.c

## Purpose
`ti-opp-supply.c` is a TI OMAP OPP supply driver that plugs a platform-specific regulator transition callback into the generic OPP core. It supports optimized VDD voltages read from efuse data and sequences VDD/VBB regulator changes for OPP transitions involving ABB or SmartReflex Class0 behavior.

## Important APIs and Data Structures
- `struct ti_opp_supply_optimum_voltage_table` maps a reference OPP voltage to an efuse-derived optimized voltage.
- `struct ti_opp_supply_data` stores the optimized table, absolute maximum VDD voltage, and scratch `old_supplies`/`new_supplies` arrays.
- `struct ti_opp_supply_of_data` stores compatible-specific flags, efuse voltage mask, and unit interpretation.
- `_store_optimized_voltages()` maps the efuse resource, parses `ti,efuse-settings`, reads `ti,absolute-max-voltage-uv`, and builds the voltage mapping table.
- `_get_optimal_vdd_voltage()` returns the optimized VDD for a target reference voltage when available.
- `_opp_set_voltage()` validates min/target/max and calls `regulator_set_voltage_triplet()`.
- `ti_opp_config_regulators()` is the callback registered with the OPP core.
- `ti_opp_supply_probe()` reads match data, loads efuse voltages if needed, and registers the regulator callback for CPU0.

## Control Flow
- Probe obtains compatible data with `device_get_match_data()`, stores it as driver data, optionally reads optimized voltages from the memory resource and DT properties, and calls `dev_pm_opp_set_config_regulators(cpu_dev, ti_opp_config_regulators)`.
- Efuse parsing expects `ti,efuse-settings` as reference-voltage/offset pairs. For each pair it reads the efuse register, applies the compatible mask and shift, converts mV to uV when needed, and falls back to the reference voltage when efuse value is zero.
- During an OPP transition, `ti_opp_config_regulators()` obtains the new OPP supplies and frequencies, computes optimized VDD, raises the minimum VDD to the optimized value if needed, then sequences VDD and VBB differently for scale-up versus scale-down. On failure it fetches old supplies and attempts to restore VBB then VDD.

## Dependencies
- Generic OPP exported APIs and regulator callback registration from `<linux/pm_opp.h>`.
- Regulator consumer APIs, platform device resources, OF match data, MMIO mapping, CPU device lookup, and module platform driver infrastructure.
- DT compatibles: `ti,omap-opp-supply`, `ti,omap5-opp-supply`, and `ti,omap5-core-opp-supply`.

## Integration Points
- The OPP core invokes `ti_opp_config_regulators()` from `_set_opp()` when changing OPPs for the configured CPU device.
- OPP supply arrays come from `dev_pm_opp_get_supplies()` and must match two regulators: VDD at index 0 and VBB at index 1.
- CPUFreq/CPU OPP transitions indirectly use this driver when the platform registers it and CPU0 has a compatible OPP table/configuration.

## Risks
- `opp_data` is a single static global, so the driver is structured for one active platform data instance rather than multiple independent devices.
- `ti_opp_config_regulators()` warns but does not hard-fail before using `regulators[1]`; the callback assumes exactly two regulators.
- Probe calls `get_cpu_device(0)` without checking for `NULL` before registering the OPP config callback.
- Restore logic only runs after a failed transition and depends on old OPP supplies being readable; partial regulator changes can still remain if restore also fails.
- Efuse property length or unit mistakes can silently produce unsafe voltages unless validation catches the range later.

## Test and Build Signals
- Built through `drivers/opp/Makefile` when `CONFIG_ARM_TI_CPUFREQ` selects `ti-opp-supply.o`.
- Probe requires a matching platform device, an MMIO resource for optimized-voltage compatibles, valid `ti,efuse-settings`, and `ti,absolute-max-voltage-uv`.
- Runtime signals include successful OPP regulator config registration, debug logs showing efuse voltage table entries, and no invalid voltage range warnings during frequency transitions.
- Test cases should include scale-up, scale-down, efuse-zero fallback, absent ABB-compatible data, regulator failure restore, and invalid DT property lengths.
