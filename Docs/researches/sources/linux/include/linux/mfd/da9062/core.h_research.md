# Research: sources/linux/include/linux/mfd/da9062/core.h

## Purpose
This header declares the shared core state and IRQ numbering for DA9061/DA9062 PMIC MFD devices.

## Important APIs/data structures
- `enum da9062_compatible_types` distinguishes DA9061 and DA9062 compatible chips.
- `enum da9061_irqs` and `enum da9062_irqs` list logical IRQ IDs for each chip, with DA9062 adding alarm and tick support relative to DA9061.
- `struct da9062` stores device, regmap, regmap IRQ data, and chip type.

## Control flow
The parent PMIC driver identifies the compatible type, initializes regmap and regmap IRQ data, fills `struct da9062`, and registers MFD children. Child drivers use the shared regmap and chip type to select valid functionality.

## Dependencies
The header includes interrupt support and DA9062 register definitions. It depends on regmap/regmap-irq and DA9061/DA9062 MFD child drivers.

## Integration points
Regulator, RTC, watchdog, onkey, GPIO, and HWMON-like children use the shared state and IRQ IDs. The register definitions are pulled in through `registers.h` for direct use by child drivers.

## Risks
DA9061 and DA9062 have different IRQ sets and counts; using `DA9062_NUM_IRQ` for DA9061 or vice versa would misconfigure regmap IRQ tables. The structure does not carry chip IRQ/base fields directly, so implementation code must keep IRQ metadata elsewhere or in regmap IRQ data.

## Test/build signals
Compile DA9061/DA9062 MFD and children. Runtime signals include correct compatible-type selection, IRQ table size per chip, child registration, and successful regmap access using DA9062AA register constants.
