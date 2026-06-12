# Research: sources/linux/drivers/mfd/intel_soc_pmic_chtdc_ti.c

## Purpose
This I2C MFD driver supports the Intel SoC Dollar Cove TI PMIC. It creates a simple 8-bit regmap, a level-1 regmap IRQ chip, and child devices for power button, ADC, thermal, power source, battery, and region access.

## Important APIs/Data Structures
The main data is `struct intel_soc_pmic`, populated with an I2C regmap, IRQ number, and regmap IRQ chip data. `chtdc_ti_irqs` maps selected level-1 interrupt bits, and `chtdc_ti_dev` defines the MFD cells and their IRQ resources.

## Control Flow
`chtdc_ti_probe()` allocates PMIC state, initializes an I2C regmap with single-register reads, stores the client IRQ, adds the regmap IRQ chip, and registers all child devices with the IRQ domain returned by regmap IRQ.

## Dependencies
It depends on I2C, ACPI ID matching, regmap, regmap IRQ, MFD core, and generic IRQ flags.

## Integration Points
It matches ACPI ID `INT33F5`. Child drivers bind to names like `chtdc_ti_pwrbtn`, `chtdc_ti_adc`, and `chtdc_ti_battery`.

## Risks
The driver assumes `i2c->irq` is valid. The hardware cannot read multiple registers at once, so regmap must retain `use_single_read`.

## Test/Build Signals
Runtime signals include successful I2C probe, regmap IRQ domain creation, MFD child devices, and IRQ disable on suspend/shutdown with re-enable on resume.
