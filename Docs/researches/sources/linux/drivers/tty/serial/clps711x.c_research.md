# Research: sources/linux/drivers/tty/serial/clps711x.c

## Purpose
This file implements a serial-core UART driver for CLPS711x/EP7209-style serial ports. It supports two `ttyCL` ports, split TX/RX IRQ handling, syscon-backed UART enable/status bits, optional modem-control GPIOs, IrDA line discipline switching, and a printk console.

## Important APIs and Data Structures
`struct clps711x_port` wraps `struct uart_port` with TX enable state, a separate RX IRQ, a syscon `regmap`, and `struct mctrl_gpios`. `clps711x_uart` is the registered `struct uart_driver`, and `uart_clps711x_ops` supplies serial-core callbacks. Register definitions cover `UARTDR` data/status bits and `UBRLCR` baud, frame, parity, break, and FIFO fields.

## Control Flow
`uart_clps711x_probe()` allocates the port, obtains the UART clock, maps MMIO, obtains TX and RX IRQs, looks up the `syscon` phandle, initializes modem GPIOs, adds the port, disables the hardware when it is not a console, and requests both IRQs with devm helpers. TX interrupts write `x_char` or drain the xmit FIFO until the syscon transmit-full flag is set, then disable the TX IRQ when no data remains. RX interrupts poll the syscon RX-empty bit, read `UARTDR`, update error counters and TTY flags, pass sysrq characters, and push the flip buffer. Startup clears break and enables `SYSCON_UARTEN`; shutdown clears that bit.

## Dependencies
The driver depends on serial core, TTY flip buffers, clocks, platform resources, OF aliases, syscon/regmap access to CLPS711x system registers, CLPS711x MFD register definitions, and `serial_mctrl_gpio` helpers.

## Integration Points
The platform driver matches `"cirrus,ep7209-uart"` and expects a `syscon` phandle plus two IRQ resources. It registers `ttyCL` with major 204 and minor 40. Console support uses `clps711x_console`, `uart_console_write()`, and optional setup from current hardware state when no console options are supplied. `set_ldisc` toggles `SYSCON1_SIREN` on line 0 for `N_IRDA`.

## Risks
TX enable state is mirrored in software and IRQ enable/disable calls, so unbalanced interrupt state changes could stall transmission. The driver masks unsupported termios features such as mark/space parity and break ignore handling. RX and TX are separate interrupts, so platform data must provide both correctly. Syscon status is essential for FIFO state; an incorrect phandle breaks normal operation even when MMIO mapping succeeds.

## Test and Build Signals
Build coverage requires `CONFIG_SERIAL_CLPS711X` and, for console paths, `CONFIG_SERIAL_CLPS711X_CONSOLE`. Runtime signals include both IRQs requested, syscon UART enable toggling, `ttyCL` registration, transmit wakeups when the FIFO drains, RX parity/frame/overrun counters, modem GPIO behavior, IrDA mode changes on line-discipline switch, and working console output.
