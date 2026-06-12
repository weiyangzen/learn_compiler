# Research: sources/linux/arch/mips/bcm63xx/dev-pcmcia.c

## Purpose
Registers the BCM63xx PCMCIA controller with platform resources and configuration data.

## Important APIs/Data Structures
- Key functions: `bcm63xx_pcmcia_register()`
- Data structures/types: `struct resource`, `struct bcm63xx_pcmcia_platform_data`, `struct platform_device`

## Control Flow
`bcm63xx_pcmcia_register()` fills the platform-data structure, resource windows, and IRQs before publishing the platform device.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<asm/bootinfo.h>`, `<linux/platform_device.h>`, `<bcm63xx_cs.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_dev_pcmcia.h>`, `<bcm63xx_io.h>`, `<bcm63xx_regs.h>`
- Representative call dependencies: `bcm63xx_pcmcia_register()` -> `BCMCPU_IS_6348()`, `BCMCPU_IS_6358()`, `bcm63xx_get_cpu_id()`, `bcm63xx_regset_address()`, `bcm63xx_get_irq_number()`, `config_pcmcia_cs()`

## Integration Points
Triggered only for boards that advertise PCMCIA support in their board descriptor.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
