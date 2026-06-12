# Research: sources/linux/drivers/mfd/da9062-core.c

## Purpose
This file is a combined I2C, core, IRQ, and MFD driver for Dialog DA9061 and DA9062 PMICs. It selects variant-specific child devices and regmap tables, validates silicon identity, configures IRQ polarity, clears fault logs, and registers regulators, watchdog, thermal, RTC, onkey, GPIO, and core cells.

## Important APIs/Data Structures
- `da9061_irqs`, `da9062_irqs`, `da9061_irq_chip`, and `da9062_irq_chip` describe regmap IRQ mappings over event registers A-C.
- `da9061_devs_irq/noirq` and `da9062_devs_irq/noirq` define MFD children with or without IRQ resources.
- `da9061_regmap_config` and `da9062_regmap_config` define paged I2C regmap access, MAPLE cache, and access tables.
- `da9062_i2c_probe()` is the main probe and core initialization path.

## Control Flow
Probe allocates `struct da9062`, chooses the DA9061 or DA9062 no-IRQ cell set and regmap config from match data, initializes regmap, optionally switches the chip into I2C mode, clears the fault log, and validates device/variant IDs. If an IRQ is present, it switches to the IRQ-enabled cell set, programs IRQ polarity in `CONFIG_A`, adds a regmap IRQ chip, and captures the IRQ base. Finally it registers MFD cells. Remove removes children and deletes the regmap IRQ chip.

## Dependencies
- I2C, OF, regmap, regmap-irq, MFD core, regulator OF helpers, and DA9062 register/core headers.
- PMIC child drivers matching names such as `da9062-regulators`, `da9062-watchdog`, and `da9062-rtc`.

## Integration Points
- Device tree compatibles `dlg,da9061` and `dlg,da9062` select the chip model.
- IRQ resources are delivered through the regmap IRQ domain when a parent IRQ exists.
- Child drivers share the parent regmap through the MFD device hierarchy.

## Risks
- The file supports both chips with overlapping but different resources; choosing the wrong match data causes missing cells or invalid register tables.
- IRQ polarity is accepted only for level high or level low; other trigger types fail probe.
- Remove unconditionally calls `regmap_del_irq_chip()`, so no-IRQ configurations deserve careful teardown testing.

## Test/Build Signals
- Build signal is `module_i2c_driver(da9062_i2c_driver)` with OF and I2C ID tables.
- Runtime should log detected device and variant, then register the appropriate child set.
- IRQ tests should cover thermal, onkey, regulator limit, RTC, and GPIO events depending on chip type.
