# Research: sources/linux/arch/mips/bcm63xx/dev-hsspi.c

## Purpose
Registers the BCM63xx high-speed SPI controller as a platform device.

## Important APIs/Data Structures
- Key functions: `bcm63xx_hsspi_register()`
- Data structures/types: `struct resource`, `struct platform_device`

## Control Flow
`bcm63xx_hsspi_register()` fills the controller resources and registers the device when the SoC generation supports HSSPI.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/platform_device.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_dev_hsspi.h>`, `<bcm63xx_regs.h>`
- Representative call dependencies: `bcm63xx_hsspi_register()` -> `BCMCPU_IS_6328()`, `BCMCPU_IS_6362()`, `bcm63xx_regset_address()`, `bcm63xx_get_irq_number()`, `platform_device_register()`

## Integration Points
Used by board setup alongside the standard SPI registration path.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
