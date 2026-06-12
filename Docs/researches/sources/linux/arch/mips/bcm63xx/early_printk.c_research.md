# Research: sources/linux/arch/mips/bcm63xx/early_printk.c

## Purpose
Implements minimal early-printk character output for BCM63xx before the normal serial driver stack is online.

## Important APIs/Data Structures
- Key functions: `wait_xfered()`, `prom_putchar()`

## Control Flow
`prom_putchar()` waits for transmit readiness with `wait_xfered()` and then writes the UART register directly.

## Dependencies
- Headers: `<bcm63xx_io.h>`, `<linux/serial_bcm63xx.h>`, `<asm/setup.h>`
- Representative call dependencies: `wait_xfered()` -> `bcm_uart0_readl()`, `UART_IR_STAT()`; `prom_putchar()` -> `wait_xfered()`, `bcm_uart0_writel()`

## Integration Points
Only built when `CONFIG_EARLY_PRINTK` is enabled in the BCM63xx Makefile.

## Risks
- The main risk is tight coupling to board or SoC-specific assumptions with limited self-validation in the file itself.

## Test/Build Signals
- There are no dedicated tests in this file; validation is primarily compile coverage plus successful boot or tool execution.
