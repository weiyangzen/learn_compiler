# Research: sources/linux/drivers/mfd/arizona.h

## Purpose
Defines private Arizona MFD interfaces shared by the bus glue, core, and IRQ implementation. It declares variant regmap configurations, variant IRQ chips, PM operations, and core entry points.

## Important APIs/Data Structures
- External regmap configs cover I2C and SPI transports for WM5102, WM5110, CS47L24, WM8997, and WM8998 families.
- External regmap IRQ chip declarations cover AOD and main IRQ domains for supported variants and revisions.
- `arizona_pm_ops` is exported for bus driver `.pm` fields.
- `arizona_dev_init()`, `arizona_dev_exit()`, `arizona_irq_init()`, and `arizona_irq_exit()` are the internal lifecycle API.

## Control Flow
This header has no runtime control flow. It allows `arizona-i2c.c` and `arizona-spi.c` to select transport regmaps and call the common core, while `arizona-core.c` calls IRQ setup/teardown and exports PM operations.

## Dependencies
Depends on `linux/mfd/arizona/core.h` being included before function prototypes use `struct arizona`, plus regmap, OF, and PM type definitions.

## Integration Points
The header is the compile-time contract among the Arizona MFD translation units in this subset and variant-specific regmap/patch files outside this work item.

## Risks
Declarations must match the actual variant symbols and conditional config paths. A missing or incorrectly typed declaration breaks bus glue compilation or causes wrong PM/IRQ integration.

## Test/Build Signals
Build all selected Arizona variants and both bus glue drivers. Successful link of regmap configs, IRQ chip symbols, `arizona_pm_ops`, and lifecycle functions is the primary signal for this header.
