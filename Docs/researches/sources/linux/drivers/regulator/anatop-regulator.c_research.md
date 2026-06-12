# Research: sources/linux/drivers/regulator/anatop-regulator.c

## Purpose

`anatop-regulator.c` implements Freescale/NXP ANATOP syscon-backed voltage regulators, primarily for i.MX SoCs. It builds regulator descriptors dynamically from device-tree properties and supports special core-LDO behavior including power gate, full-on bypass, cached selectors, and ramp-delay calculation.

## Important APIs and Data Structures

- `struct anatop_regulator` stores optional delay register metadata, the generated `regulator_desc`, bypass state, and cached voltage selector.
- `anatop_rops` provides basic voltage selector/list/map operations and can be augmented with enable/disable if `anatop-enable-bit` exists.
- `anatop_core_rops` adds enable, disable, is-enabled, set/get voltage selector, set/get bypass, and voltage ramp time for core regulators.
- DT properties such as `anatop-reg-offset`, `anatop-vol-bit-width`, `anatop-vol-bit-shift`, `anatop-min-bit-val`, `anatop-min-voltage`, `anatop-max-voltage`, and optional delay properties define the descriptor at runtime.
- `LDO_POWER_GATE` and `LDO_FET_FULL_ON` are special selector values for disabled and bypass/full-on hardware states.

## Control Flow

Probe allocates an `anatop_regulator`, reads `regulator-name`, gets regulator init data, forces the supply regulator name to `vin`, finds the parent syscon regmap, and reads required voltage bitfield and range properties. It then computes `n_voltages`, selector mask, min voltage, step, linear minimum selector, and dropout.

If the regulator has core delay metadata, it uses `anatop_core_rops`, reads the current selector, detects bypass, applies fallback selectors for `vddpu` and `vddpcie`, and rejects invalid disabled defaults. Otherwise it uses basic ops and optionally wires standard regmap enable/disable to `anatop-enable-bit`.

Core enable writes either cached selector or full-on selector depending on bypass state. Disable writes the power-gate selector. Voltage set/get cache selectors while bypassed or disabled so the voltage can be restored when enabled. Ramp-delay calculation reads the configured delay register and computes microseconds only for upward selector changes.

## Dependencies

- Device-tree node compatible `fsl,anatop-regulator`.
- Parent ANATOP syscon node resolvable by `syscon_node_to_regmap()`.
- Regulator OF helpers and regmap selector helpers.
- Required DT properties for voltage bitfield and voltage range.

## Integration Points

- Registers platform driver `anatop_regulator` at `postcore_initcall`, making it available early for SoC power rails.
- Exposes dynamically named regulators from `regulator-name`.
- Integrates with SoC cpufreq and PHY consumers through special `vddpu` and `vddpcie` default selector handling.

## Risks

- `anatop_rops` is a mutable static ops structure; when one non-core regulator has `anatop-enable-bit`, enable/disable callbacks are installed globally for later basic regulators.
- Required DT properties drive register offsets and masks directly, so binding mistakes can manipulate the wrong syscon bits.
- Default selector fallback is name-based and limited to `vddpu` and `vddpcie`.
- Bypass state is cached in driver memory and sanity-checked with `WARN_ON`, but external register changes can desynchronize it.
- The probe path contains duplicated error logging for missing `anatop-min-bit-val`.

## Test and Build Signals

- Built as platform driver `anatop_regulator`.
- Compile coverage should include syscon, OF address, and regulator OF helpers.
- Runtime tests should cover core and non-core regulator nodes, missing required DT properties, optional `anatop-enable-bit`, bypass toggling, disabled initial state, selector cache restoration, ramp-delay calculations, and special defaults for `vddpu` and `vddpcie`.
