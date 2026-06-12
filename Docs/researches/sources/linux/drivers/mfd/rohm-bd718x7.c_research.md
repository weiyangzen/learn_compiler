# Research: sources/linux/drivers/mfd/rohm-bd718x7.c

## Purpose
This file is the MFD core for ROHM BD71837, BD71847, and compatible BD71850 PMICs. It registers PMIC, clock, and power-button children and exposes a small regmap-backed interrupt controller for power and reset events.

## Important APIs/Data Structures
`bd718xx_i2c_probe()` is the probe function. Variant-specific child sets are `bd71837_mfd_cells` and `bd71847_mfd_cells`, both including a `gpio-keys` child with `bd718xx_powerkey_data`. `bd718xx_irqs` and `bd718xx_irq_chip` describe the single interrupt-status register and mask register. `bd718xx_regmap_config` defines 8-bit registers, volatile status range, maximum register, and maple cache.

## Control Flow
Probe requires `i2c->irq`, selects the MFD cell array from OF match data, initializes the I2C regmap, adds the regmap IRQ chip, optionally programs short and long power-button press durations from DT properties, maps `BD718XX_INT_PWRBTN_S` into the gpio-keys button IRQ, and adds child devices using the regmap IRQ domain.

## Dependencies
The driver depends on I2C, OF matching, regmap, regmap-IRQ, MFD core, input/gpio-keys data structures, and `linux/mfd/rohm-bd718x7.h` constants. It uses `subsys_initcall()` so PMIC consumers can bind early in boot.

## Integration Points
OF compatibles are `rohm,bd71837`, `rohm,bd71847`, and `rohm,bd71850`. Children are named `bd71837-clk`, `bd71837-pmic`, `bd71847-clk`, `bd71847-pmic`, and `gpio-keys`. DT properties `rohm,short-press-ms` and `rohm,long-press-ms` tune PMIC power-button timing.

## Risks
The static `button` object is modified with the resolved virtual IRQ, so more than one PMIC instance would share mutable platform data. Probe fails if no IRQ is configured, making boards without interrupt wiring unsupported. The press-duration conversion clamps to 15 but otherwise trusts millisecond properties.

## Test/Build Signals
Build coverage comes from enabling the ROHM BD718x7 MFD driver and its child drivers. Runtime signals include early probe before consumers, successful regmap IRQ registration, `gpio-keys` receiving the short-press IRQ, and child devices appearing for the selected compatible.
