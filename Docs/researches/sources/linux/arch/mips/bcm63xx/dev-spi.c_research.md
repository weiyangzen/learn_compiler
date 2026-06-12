# Research: sources/linux/arch/mips/bcm63xx/dev-spi.c

## Purpose
Registers the standard BCM63xx SPI master controller as a platform device.

## Important APIs/Data Structures
- Key functions: `bcm63xx_spi_register()`
- Data structures/types: `struct resource`, `struct platform_device`

## Control Flow
`bcm63xx_spi_register()` assigns MMIO/IRQ resources and platform data, then calls platform registration if the SoC exposes the block.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/export.h>`, `<linux/platform_device.h>`, `<linux/err.h>`, `<linux/clk.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_dev_spi.h>`, `<bcm63xx_regs.h>`
- Representative call dependencies: `bcm63xx_spi_register()` -> `BCMCPU_IS_6328()`, `BCMCPU_IS_6345()`, `bcm63xx_regset_address()`, `bcm63xx_get_irq_number()`, `BCMCPU_IS_6338()`, `BCMCPU_IS_6348()`

## Integration Points
Complements `dev-hsspi.c` and is invoked from board registration.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
