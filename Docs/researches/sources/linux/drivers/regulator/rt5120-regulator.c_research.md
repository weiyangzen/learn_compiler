# Research: sources/linux/drivers/regulator/rt5120-regulator.c

## Purpose
This platform driver registers the regulators of a Richtek RT5120 PMIC from a parent regmap device. It supports four bucks, one LDO, and one external enable regulator, with programmable mode, suspend state, active discharge, and fault reporting where applicable.

## Important APIs/Data Structures
- `struct rt5120_priv` contains the platform device, parent regmap, and dynamically filled descriptor array.
- `rt5120_fillin_regulator_desc()` initializes descriptors for `buck1`, `buck2`, `buck3`, `buck4`, `ldo`, and `exten`.
- Ops sets are split into `rt5120_buck1_ops`, `rt5120_buck234_ops`, `rt5120_ldo_ops`, and `rt5120_exten_ops`.
- `rt5120_regu_match[]` maps OF child names for parsing constraints.
- `rt5120_device_property_init()` applies top-level hiccup behavior properties.

## Control Flow
Probe gets the parent regmap, applies UV/OV hiccup configuration from parent OF properties, builds and matches regulator descriptors against the parent `regulators` node, validates fixed-voltage constraints for non-buck1 regulators, then registers all six regulators. Buck1 supports actual I2C voltage selection and suspend voltage; other rails are treated as fixed voltage, deriving `fixed_uV` from DT constraints.

## Dependencies
The driver depends on a parent MFD/regmap device, OF regulator matching, regulator machine constraints, and platform-device registration. It binds as `rt5120-regulator`.

## Integration Points
Board DT must provide a parent `regulators` node with child names matching `buck1`, `buck2`, `buck3`, `buck4`, `ldo`, and `exten`. Optional parent properties `richtek,enable-undervolt-hiccup` and `richtek,enable-overvolt-hiccup` configure protection behavior.

## Risks
The error flag path uses a 3-byte raw read into an `unsigned int`; this assumes the architecture and regmap raw layout give the intended bit positions. Non-buck1 regulators require equal min/max constraints if init data exists; variable constraints fail probe. The `exten` regulator has no active-discharge or error ops.

## Test/Build Signals
Build with platform, OF regulator, regmap, and regulator core. Runtime tests should cover property initialization, missing `regulators` node failure, buck1 voltage/suspend voltage, fixed-voltage validation for other rails, mode setting for bucks, and PG/UV/OV/hot-die error reporting.
