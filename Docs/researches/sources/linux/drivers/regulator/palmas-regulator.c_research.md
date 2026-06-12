# Research: sources/linux/drivers/regulator/palmas-regulator.c

## Purpose

This driver registers regulators for TI Palmas-family PMICs and the related TPS65917 variant. It supports SMPS rails, LDOs, external resource regulators, combined/slaved SMPS configurations, sleep/roof-floor external control, ramp configuration, bypass-capable rails, and DT-derived platform data.

## Important APIs and Data Structures

- `palmas_regs_info` tables describe register addresses, supply names, and sleep requestor IDs for each chip family.
- `struct palmas_pmic_driver_data` selects per-family regulator ranges, match arrays, register info, sleep requestors, and registration callbacks.
- `palmas_ops_smps`, `palmas_ops_ext_control_smps`, `palmas_ops_smps10`, `palmas_ops_ldo`, `palmas_ops_ldo9`, `palmas_ops_extreg`, and TPS65917-specific ops define rail behavior.
- `palmas_dt_to_pdata()` converts regulator child nodes into `struct palmas_pmic_platform_data` and per-rail `struct palmas_reg_init`.
- Registration functions `palmas_smps_registration()`, `tps65917_smps_registration()`, `palmas_ldo_registration()`, and `tps65917_ldo_registration()` build descriptors dynamically before registration.

## Control Flow

Probe obtains the parent `struct palmas`, selects driver data from OF match data, allocates platform/private state, applies a TPS659038 register quirk, parses DT regulator data, reads SMPS slaving configuration, and then calls the chip-family SMPS and LDO registration callbacks. SMPS registration skips descriptors that are unavailable due to slaving, reads range and current mode bits before registration, configures ramp delay where supported, applies sleep/init settings, then registers descriptors. LDO/extreg registration fills descriptor fields, handles LDO8 tracking and LDO6 vibrator timing, applies bypass support for selected rails, and applies sleep/init settings. Mode changes update the current-mode cache and the active control register when the rail is enabled.

## Dependencies

The driver depends on the Palmas MFD core, parent regmap array, Palmas register macros, external control helpers such as `palmas_ext_control_req_config()`, OF regulator matching, and regulator regmap helpers. It registers through `subsys_initcall()` as platform driver `palmas-pmic`.

## Integration Points

Compatible strings include `ti,palmas-pmic`, TWL6035/6036/6037, TPS65913/914/038, TPS80036, and `ti,tps65917-pmic`. Regulator child nodes live under `regulators` and match arrays such as `smps12`, `smps123`, `ldo8`, `regen1`, or TPS65917 names like `smps1` and `ldo1`. DT properties such as `ti,warm-reset`, `ti,roof-floor`, `ti,mode-sleep`, `ti,smps-range`, `ti,enable-ldo8-tracking`, and `ti,ldo6-vibrator` tune hardware behavior before registration.

## Risks

Descriptors are built in mutable per-device `pmic->desc[]`, but some family data tables are global and are modified for TPS659038, so variant-specific changes must not leak unexpectedly. Slaved SMPS combinations alter which IDs are registered, and incorrect hardware slaving detection can expose unavailable rails or hide valid ones. External control operations omit normal enable/disable callbacks, so consumers must understand roof-floor controlled rails. `palmas_dt_to_pdata()` logs parse errors from `of_regulator_match()` but returns success in that path, which can leave probe continuing with less DT data than expected.

## Test and Build Signals

Build should cover Palmas MFD headers and regulator APIs. Probe tests should exercise Palmas and TPS65917 compatible paths, slaved and non-slaved SMPS configurations, TPS659038 REGEN2/REGEN3 behavior, LDO8 tracking, LDO6 vibrator timing, and roof-floor external control. Runtime checks should verify SMPS mode transitions, ramp delay selection, voltage range selection, bypass on SMPS10/LDO9/TPS65917 LDO1/2, and absence of registration failures for skipped unavailable rails.
