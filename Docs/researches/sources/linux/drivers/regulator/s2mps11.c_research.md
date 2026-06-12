# Research: sources/linux/drivers/regulator/s2mps11.c

## Purpose
This file is a multi-family Samsung PMIC regulator driver. It supports S2MPG10, S2MPG11, S2MPS11, S2MPS13, S2MPS14, S2MPS15, S2MPU02, and S2MPU05 regulator sets, covering large arrays of LDOs, bucks, boost-like rails, suspend modes, ramp control, and external-control wiring.

## Important APIs and Data Structures
`struct s2mps11_info` stores the active Samsung device type, grouped ramp delays, and a suspend-state bitmap. `struct s2mpg10_regulator_desc` wraps `struct regulator_desc` with S2MPG1x-specific enable ramp rate and external-control selector fields. Multiple ops tables are selected by family and regulator type: S2MPS11 buck ops add custom ramp timing, S2MPS14-style ops add suspend disable support, S2MPG1x ops support linear ranges, ramp tables, and optional no-op enable for external control, and S2MPU02/S2MPU05 ops use their own register layouts. Large descriptor arrays encode family-specific regulator inventories.

## Control Flow
`s2mps11_pmic_probe()` reads the device type from the platform ID, selects the matching descriptor array and regulator count, duplicates S2MPG1x descriptors when needed so OF parsing can mutate ops and enable values, inherits the parent OF node, and registers each regulator. For S2MPG10/S2MPG11, `s2mpg10_of_parse_cb()` parses `samsung,ext-control`, validates the requested external-control source for the specific rail, sets `pctrlsel_val`, changes `enable_val`, and advances the ops pointer to the external-control ops variant. After registration, `s2mps11_handle_ext_control()` writes external-control selector registers and enables the underlying rail. For S2MPS11-family bucks, ramp delay and voltage transition time are computed with grouped state; for suspend disable, the driver records suspend-state bits and writes family-specific suspend enable/disable values only if the regulator is already enabled.

## Dependencies
The driver depends on the Samsung MFD core and many family-specific MFD headers, the regulator framework, regmap, platform devices, GPIO descriptors for external control, and DT bindings for S2MPG10 regulator external-control values. The parent MFD owns `regmap_pmic` and creates one of the named platform devices in `s2mps11_pmic_id`.

## Integration Points
Device-tree child nodes are matched under `regulators` using family-specific names such as `BUCK1`, `LDO3`, `buck1m`, or `ldo1s`. External-control GPIOs or selector properties integrate board power signals with regulator enable behavior. Regulator suspend operations integrate with system power management through `.set_suspend_disable`, and ramp constraints integrate through regulator-core ramp-delay callbacks.

## Risks
The file has a high density of macro-generated descriptors, so register-offset mistakes are hard to spot and can affect many rails. S2MPG1x OF parsing mutates duplicated descriptor ops by incrementing the ops pointer, which depends on the ops arrays remaining ordered as standard then external-control. External-control setup is split between OF parse and post-registration hardware writes, creating partial-configuration risks if a late write fails. Suspend behavior differs by family and regulator ID, making regressions likely when adding new PMIC variants.

## Test and Build Signals
Build coverage should compile all included Samsung MFD headers and the DT binding header. Runtime validation should be per-family: probe the correct platform ID, confirm regulator counts match descriptor arrays, test voltage selection on LDOs and bucks, verify ramp-delay register writes, validate suspend-disable behavior for exempt rails, and exercise S2MPG10/S2MPG11 external-control properties including invalid values and selector register programming.
