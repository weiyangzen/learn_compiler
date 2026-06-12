# Research: sources/linux/drivers/regulator/mt6380-regulator.c

## Purpose

This driver registers MT6380 PMIC buck, LDO, and fixed regulators. It exposes voltage control and normal versus force-PWM mode switching through a shared parent regmap.

## Important APIs and Data Structures

- `struct mt6380_regulator_info` embeds a `struct regulator_desc` and stores optional voltage-on and mode register metadata.
- `MT6380_BUCK`, `MT6380_LDO`, and `MT6380_REG_FIXED` build the indexed `mt6380_regulators[]` table.
- `mt6380_volt_range_ops`, `mt6380_volt_table_ops`, and `mt6380_volt_fixed_ops` select range, table, or fixed-voltage regulator operations.
- Voltage metadata is split between linear ranges for bucks and selector tables for LDOs.

## Control Flow

`mt6380_regulator_probe()` gets the parent regmap and loops over `MT6380_MAX_REGULATOR`, registering every descriptor with driver data pointing at the matching `mt6380_regulator_info`. Normal enable, disable, status, and voltage selector operations use regulator regmap helpers. Mode set/get translate `REGULATOR_MODE_NORMAL` and `REGULATOR_MODE_FAST` into the PMIC's AUTO/FORCE_PWM bitfields using each descriptor's `modeset_reg` and `modeset_mask`.

## Dependencies

The driver depends on a parent platform/MFD device that provides a regmap, MT6380 regulator ID definitions from `linux/regulator/mt6380-regulator.h`, and the regulator core. It has both platform ID and OF compatible matching for `mediatek,mt6380-regulator`.

## Integration Points

The platform driver name is `mt6380-regulator`; OF regulator matching uses names such as `buck-vcore1`, `buck-vcore`, `ldo-vm`, and `ldo-vphy`. Consumers access rails through standard regulator APIs, while board constraints are parsed by the regulator core through each descriptor's `of_match`.

## Risks

The probe path does not check whether `dev_get_regmap()` returned NULL before using it in registration, so a malformed parent setup may fail later through regmap operations rather than at probe. The descriptor table must match `MT6380_ID_*` ordering. Fixed regulators set `.min_uV` rather than `.fixed_uV`, so behavior depends on `regulator_list_voltage_linear` and `n_voltages = 1` semantics. Mode operations assume every registered rail has a valid `modeset_mask`.

## Test and Build Signals

Build should validate the MT6380 header and regulator helper usage. Probe should register all `MT6380_MAX_REGULATOR` rails without `failed to register` errors. Runtime validation should include selector reads/writes for range and table rails, enable/disable for every rail, and mode transitions between normal and fast for bucks, LDOs, and fixed rails.
