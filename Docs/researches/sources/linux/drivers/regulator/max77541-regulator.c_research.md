# Research: sources/linux/drivers/regulator/max77541-regulator.c

## Purpose
This platform driver registers the regulator portion of MAX77540/MAX77541 MFD devices, exposing two buck regulators with chip-specific pickable voltage ranges.

## Important APIs/data structures
`max77540_regulators_desc[]` and `max77541_regulators_desc[]` hold two buck descriptors each. `max77540_buck_ranges[]` and `max77541_buck_ranges[]` express three selectable voltage range groups using `linear_range_selectors_bitfield`. The descriptors use `MAX77541_REG_EN_CTRL`, per-buck `VOUT`, and per-buck `CFG1` range bits from the MFD header.

## Control flow
`max77541_regulator_probe()` retrieves the parent `struct max77541`, chooses the descriptor array based on `max77541->id`, and registers both regulators. All actual register access is delegated to regulator core regmap helpers.

## Dependencies
The file depends on the MAX77541 MFD parent for device identity and regmap-backed register definitions. It also depends on platform device registration and the regulator framework.

## Integration points
It binds to platform IDs `max77540-regulator` and `max77541-regulator`, typically spawned by the MFD core. Regulator DT matching uses `regulators` children named `buck1` and `buck2`.

## Risks
Unsupported parent IDs abort probe. Because `config.dev` is set to the parent but registration is devm-managed on the child device, changes to parent/child lifetime handling should be reviewed carefully. Voltage range selection is chip-specific; mixing MAX77540 and MAX77541 descriptors would produce incorrect voltages.

## Test/build signals
Build with `CONFIG_MFD_MAX77541`-style parent support plus regulator framework. Runtime validation should confirm two buck regulators, correct range selection for each chip ID, and working enable/voltage operations through the parent regmap.
