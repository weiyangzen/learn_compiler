# Research: sources/linux/drivers/tty/serial/8250/8250_uniphier.c

## Purpose
This file adapts UniPhier on-chip UARTs to the generic 8250 core. The hardware is 8250-like but has a shifted MMIO32 layout, shared register addresses for CHAR/FCR and LCR/MCR, no standard SCR, and a separate divisor latch register. The driver provides custom accessors, clock handling, early console setup, and system sleep support.

## Important APIs And Data Structures
- `struct uniphier8250_priv` stores the registered line, clock, and a spinlock used for read-modify-write updates to shared 32-bit register addresses.
- `UNIPHIER_UART_CHAR_FCR`, `UNIPHIER_UART_LCR_MCR`, and `UNIPHIER_UART_DLR` define the nonstandard register locations.
- `uniphier_serial_in()` maps standard UART offsets onto UniPhier offsets and extracts the correct byte from shared 32-bit registers.
- `uniphier_serial_out()` handles normal writes directly and shared-register writes with locked read-modify-write operations.
- `uniphier_serial_dl_read()` and `uniphier_serial_dl_write()` access the dedicated divisor latch register.
- `uniphier_early_console_setup()` configures earlycon as MMIO32/regshift 2 and avoids divisor programming by setting `device->baud = 0`.

## Control Flow
Probe obtains the memory resource, maps registers, allocates private data, gets/enables the clock, initializes the 8250 port as fixed `PORT_16550A`, reads generic UART properties, enables FIFO capability and optional AFE capability from the `auto-flow-control` property, installs custom serial and divisor callbacks, then registers the port with the 8250 core. Remove unregisters and disables the clock.

Suspend calls `serial8250_suspend_port()` and disables the clock unless the UART is an active console with console suspend disabled. Resume re-enables the clock when needed and resumes the registered 8250 line.

## Dependencies
- Generic 8250 registration and suspend/resume helpers.
- Platform resources, device tree matching, `devm_ioremap()`, and common clock APIs.
- Early console support via `early_serial8250_setup()` and `OF_EARLYCON_DECLARE()`.
- Device tree compatible `"socionext,uniphier-uart"` and optional property `auto-flow-control`.

## Integration Points
- Built by `CONFIG_SERIAL_8250_UNIPHIER` as `8250_uniphier.o`.
- Reuses the 8250 core for tty registration, interrupts, termios, and console write behavior after supplying hardware-specific register access.
- Early console uses the same compatible string as the platform driver, preserving boot-console output before probe.
- Optional hardware flow control is surfaced through `UART_CAP_AFE` when requested by device tree.

## Risks
- Shared CHAR/FCR and LCR/MCR addresses require locked read-modify-write. Any future direct MMIO access bypassing these callbacks could corrupt neighboring register bits.
- The driver suppresses `UART_LCR_DLAB` because the hardware has no divisor latch access bit; generic code that assumes DLAB side effects must continue to use the custom divisor callbacks.
- Probe returns directly on `uart_read_port_properties()` failure after enabling the clock, so error-path clock cleanup needs auditing.
- Earlycon assumes the bootloader initialized baud because divisor programming is intentionally skipped.

## Test/Build Signals
- Build signal: requires `CONFIG_SERIAL_8250_UNIPHIER` with `SERIAL_8250` and UniPhier or `COMPILE_TEST`.
- Runtime signal: device tree probing should register fixed 16550A-compatible ttyS lines using the custom accessors.
- Runtime signal: early console should work with `"socionext,uniphier-uart"` without changing the bootloader baud.
- Runtime signal: tests should cover writes to FCR/LCR/MCR/SCR-equivalent paths and verify that neighboring shared-register bytes remain intact.
