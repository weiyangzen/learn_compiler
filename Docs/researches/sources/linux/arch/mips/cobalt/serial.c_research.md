# Research: sources/linux/arch/mips/cobalt/serial.c

## Purpose
- Registers the onboard UART as a `serial8250` platform device except on Qube1 systems, which lack a UART.

## Important APIs and Data Structures
- `cobalt_uart_resource[]` describes the MMIO range and IRQ.
- `cobalt_serial8250_port[]` provides UART clock, I/O type, remap flags, and mapbase for the 8250 core.
- `cobalt_uart_add()` constructs the platform device and installs `PLAT8250_DEV_PLATFORM` metadata.

## Control Flow
- On `device_initcall`, the function first suppresses registration for Qube1, otherwise allocates the device, attaches resources, and registers it.

## Dependencies
- Depends on board identification from `cobalt.h`, IRQ numbering from local headers, and the 8250 platform driver.

## Integration Points
- Complements early-printk setup done in `setup.c` by later instantiating the full serial driver.

## Risks
- The board-ID gate is binary; if another UART-less variant exists it would still attempt registration.

## Test/Build Signals
- Signals include absence of a UART device on Qube1 and successful 8250 probe on other boards.
