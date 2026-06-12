# Research: sources/linux/drivers/mfd/bd9571mwv.c

## Purpose
Provides the ROHM BD9571MWV-M and BD9574MWF-M PMIC MFD parent. It identifies the product, selects variant-specific regmap access tables and IRQ chip data, then registers regulator and GPIO children.

## Important APIs/Data Structures
- `bd9571mwv_cells[]` and `bd9574mwf_cells[]` name variant-specific regulator and GPIO children.
- Separate regmap access tables model readable, writable, and volatile ranges for BD9571 and BD9574.
- `bd9571mwv_irqs[]` and variant IRQ chip structures expose a one-register interrupt block.
- `bd957x_identify()` validates vendor code and reads product/revision registers.
- `bd9571mwv_probe()` reads product code before regmap creation to choose configuration.

## Control Flow
Probe reads product code with raw SMBus, selects BD9571 or BD9574 tables/cells/IRQ chip, initializes regmap, validates vendor/product/revision, registers a devm regmap IRQ chip on the client IRQ, and adds variant child devices with the IRQ domain.

## Dependencies
Depends on I2C, regmap/regmap-irq, MFD core, ROHM/BD9571 register definitions, and an IRQ line for interrupt-chip registration.

## Integration Points
Regulator and GPIO children bind to variant-specific names and share the parent regmap. GPIO interrupt resources are resolved through the regmap IRQ domain.

## Risks
Probe requires product-code access before regmap policies are active. Register access tables differ by variant; using the wrong one can block legal DVFS or GPIO operations. The driver does not appear to handle absent IRQ lines specially.

## Test/Build Signals
Build with BD9571MWV MFD and child drivers. Runtime validation should cover both product codes, vendor validation failure, IRQ-domain creation, child probing, and GPIO interrupt delivery.
