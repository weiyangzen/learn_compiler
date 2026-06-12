# Research: sources/linux/arch/mips/bcm63xx/dev-uart.c

## Purpose
Registers BCM63xx UART lines as platform serial devices.

## Important APIs/Data Structures
- Key functions: `bcm63xx_uart_register()`
- Data structures/types: `struct resource`, `struct platform_device`

## Control Flow
`bcm63xx_uart_register()` selects the requested UART unit, assigns resources, and registers the matching platform device.

## Dependencies
- Headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/platform_device.h>`, `<bcm63xx_cpu.h>`, `<bcm63xx_dev_uart.h>`
- Representative call dependencies: `bcm63xx_uart_register()` -> `ARRAY_SIZE()`, `BCMCPU_IS_3368()`, `BCMCPU_IS_6358()`, `BCMCPU_IS_6368()`, `bcm63xx_regset_address()`, `bcm63xx_get_irq_number()`

## Integration Points
Called very early from board setup to ensure console-capable UARTs are available.

## Risks
- Resource or platform-data mistakes may not fail here immediately; they often surface later as driver probe failures.

## Test/Build Signals
- Runtime signal: successful boot should expose the registered platform devices to their drivers.
