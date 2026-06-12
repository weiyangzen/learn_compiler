# Research: sources/linux/drivers/mfd/axp20x-i2c.c

## Purpose
Implements the I2C transport driver for X-Powers AXP PMIC MFD devices. It allocates parent state, selects common-core variant data, creates an I2C regmap, and delegates probing/removal to `axp20x.c`.

## Important APIs/Data Structures
- `axp20x_i2c_probe()` fills `struct axp20x_dev` with device and IRQ, calls `axp20x_match_device()`, initializes regmap, and calls `axp20x_device_probe()`.
- `axp20x_i2c_remove()` calls `axp20x_device_remove()`.
- OF match table covers AXP152/192/202/209/221/223/313A/323/717/803/806/15060.
- ACPI match `INT33F4` maps to AXP288.

## Control Flow
Probe allocates state, stores it as driver data, asks the core to select cells/regmap/IRQ chip based on firmware match data, initializes I2C regmap with the selected config, then enters common MFD registration. Removal removes common-core children and IRQ resources.

## Dependencies
Depends on I2C, OF/ACPI matching, regmap I2C, and exported AXP20x core functions.

## Integration Points
This file is the I2C entry point for many AXP variants. The common core handles all child device and IRQ topology decisions after this file supplies the bus-specific regmap.

## Risks
The `i2c_device_id` table has names but no driver data, so non-OF/non-ACPI instantiation must still provide match data through modern device matching or the core sees an invalid variant. Removal assumes probe reached common core setup.

## Test/Build Signals
Build with AXP20x I2C and target variants. Runtime checks include OF and ACPI matches, regmap creation, common-core variant log, regulator-only behavior with no IRQ, and clean remove.
