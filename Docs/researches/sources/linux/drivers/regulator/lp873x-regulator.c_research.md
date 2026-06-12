# Research: sources/linux/drivers/regulator/lp873x-regulator.c

## Purpose
This platform driver registers regulators for the TI LP873x PMIC MFD: two BUCK rails and two LDO rails. It uses descriptor macros, linear voltage ranges, current-limit tables, and a custom buck ramp-delay setter.

## Important APIs/Data Structures
`struct lp873x_regulator` embeds a `struct regulator_desc` plus `ctrl2_reg` for ramp configuration. The `LP873X_REGULATOR()` macro populates descriptors with supply names, OF matches, vsel/enable registers, linear ranges, current-limit selector registers, and ramp defaults. `lp873x_buck_uA` and `lp873x_buck_ramp_delay` define current and slew choices.

## Control Flow
Probe obtains `struct lp873x` from the parent MFD, prepares `regulator_config` with parent OF node, driver data, and regmap, then registers all four descriptors. Buck ramp-delay requests are rounded to the nearest supported register value and written to each buck's CTRL_2 register; the selected value is copied into constraints.

## Dependencies
The driver depends on `linux/mfd/lp873x.h`, regmap, bitfield helpers, platform-device instantiation by the MFD, and regulator core current-limit helpers.

## Integration Points
OF regulator nodes under `"regulators"` match `"buck0"`, `"buck1"`, `"ldo0"`, and `"ldo1"`. Parent MFD register definitions supply masks and addresses. Consumers can use voltage, ramp-delay, and current-limit operations on bucks.

## Risks
Ramp-delay logic assumes `rdev->constraints` is non-null. LDO descriptors carry current-limit fields from the macro even though LDO ops do not expose current-limit callbacks. Wrong parent device type or regmap breaks all generic operations.

## Test/Build Signals
Build requires LP873x MFD headers. Runtime checks should verify four regulators register, buck current-limit selectors map correctly, LDO voltage range has 26 selectors, ramp writes hit the right CTRL_2 register, and voltage-time calculations reflect updated ramp constraints.
