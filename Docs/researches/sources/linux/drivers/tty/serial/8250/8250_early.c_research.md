# Research: sources/linux/drivers/tty/serial/8250/8250_early.c

## Purpose
Implements early console support for 8250/16550 UARTs before the full serial driver discovers and names tty devices.

## Important APIs/Data Structures
Key helpers are `serial8250_early_in()`, `serial8250_early_out()`, `serial_putc()`, `early_serial8250_write()`, optional `early_serial8250_read()`, `init_port()`, and setup functions for generic, regshift-2, and OMAP early consoles.

## Control Flow
Setup validates MMIO or I/O base presence. If a baud is supplied, `init_port()` programs 8n1, disables interrupts while preserving UUE, disables FIFO, asserts DTR/RTS, and writes divisor latches. If no baud is supplied, it assumes firmware initialized the UART and only masks interrupts. The console write callback emits characters and waits for TX empty after each byte.

## Dependencies
Depends on earlycon framework, console core, serial register definitions, architecture I/O helpers, optional I/O port support, and optional console polling.

## Integration Points
Registers `EARLYCON_DECLARE(uart8250)` and `EARLYCON_DECLARE(uart)`, plus OF earlycon compatibles for ns16550, DesignWare, Tegra, XScale/MMP/PXA, and optionally OMAP UARTs.

## Risks
Early code runs before normal driver infrastructure, so it uses direct polling and minimal validation. Wrong iotype/regshift/base parameters can write to incorrect addresses. The OMAP setup only installs write callback and does not program the port.

## Test/Build Signals
Boot with `earlycon=uart8250,...` or matching DT `stdout-path` should produce early output. With console polling enabled, early read should drain available RX bytes. Later full 8250 console takeover should continue output without duplication or loss.
