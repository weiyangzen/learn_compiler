# Research: sources/linux/drivers/tty/serial/ar933x_uart.c

## Purpose

`ar933x_uart.c` is the Atheros AR933x UART driver. It binds platform/OF devices, manages the SoC-specific UART clock and fractional scale/step baud generator, supports GPIO-backed modem control and RS485 direction, and exposes `ttyATH*` serial ports through serial core.

## Important APIs/data structures

- `struct ar933x_uart_port` wraps `uart_port` with the UART clock, interrupt-enable shadow, min/max baud, modem-control GPIO state, and RTS GPIO for RS485.
- Inline helpers `ar933x_uart_read()`, `ar933x_uart_write()`, and `ar933x_uart_rmw*()` abstract register access and bit updates.
- `ar933x_uart_ops` implements serial-core operations, including optional console-poll hooks.
- `ar933x_uart_driver` is the `ttyATH` `uart_driver`; its console pointer is filled at init when console support is enabled.
- `ar933x_rs485_supported` advertises enabled, RTS-on-send, and RTS-after-send RS485 flags.

## Control flow

Module init registers the `uart_driver`, attaches the optional console, and registers the platform driver. Probe chooses a line from the OF `serial` alias or platform ID, obtains the IRQ, clock, and MMIO resource, enables the clock, computes min/max baud from the hardware formula, loads RS485 mode, initializes modem-control GPIOs, records the RTS GPIO if present, registers the console port array entry, and calls `uart_add_one_port()`.

Startup requests the IRQ, enables host interrupt delivery, enables RX/TX ready override bits, and enables RX interrupts. The interrupt handler first checks the host interrupt bit, locks the port, masks pending status with the shadowed interrupt enable register, handles RX valid by draining characters and TX empty by stopping TX interrupts and sending more data, then unlocks with sysrq processing.

Baud setup searches scale/step values that minimize error for the requested baud. Termios forces CS8, one stop bit, no mark/space parity, computes scale/step, disables the UART interface while changing the clock/parity registers, enables host interrupts and ready overrides, then reenables DCE mode. RX reads the data register until RX_CSR is clear and acknowledges each character by writing RX_CSR. TX sends `x_char` and FIFO data while TX_CSR indicates space; under RS485 it disables RX interrupts, drives RTS, waits for TX completion, flushes RX, reenables RX, and restores RTS after send.

Shutdown disables all UART interrupts, clears break, and frees the IRQ. Remove unregisters the port and disables the clock.

## Dependencies

The file depends on platform and OF probing, serial core, TTY flip buffers, clock APIs, memory-mapped I/O, IRQ APIs, GPIO modem-control helpers from `serial_mctrl_gpio.h`, AR933x register definitions from `asm/mach-ath79/ar933x_uart.h`, console/sysrq support, and 64-bit division helpers.

## Integration points

It integrates with OF compatible `"qca,ar9330-uart"`, platform alias `ar933x-uart`, `uart_get_rs485_mode()` device properties, GPIO modem-control descriptors, serial core `ttyATH*` devices, optional console registration, and optional polling console hooks.

## Risks

- The baud algorithm depends on scale/step search bounds; clock changes or unexpected `uartclk` values can narrow usable baud rates.
- Termios intentionally rewrites unsupported settings; callers requesting non-CS8, two stop bits, or mark/space parity will not get them.
- RS485 requires an RTS GPIO. If absent, the driver clears RS485 support and disables preconfigured RS485 mode.
- TX completion waits and RX flushing in half-duplex paths can add latency and must not run with inconsistent interrupt state.
- Host interrupt status is separate from per-cause interrupt status, so missing either check can lead to lost or spurious IRQ handling.

## Test/build signals

Relevant build signals are `CONFIG_SERIAL_AR933X`, `CONFIG_SERIAL_AR933X_CONSOLE`, `CONFIG_SERIAL_AR933X_NR_UARTS`, `CONFIG_CONSOLE_POLL`, OF, GPIO descriptor support, and ATH79 register headers. Runtime signals include `ttyATH*` creation, successful clock enable and nonzero `uartclk`, valid serial aliases, correct baud encoding across requested rates, IRQ RX/TX operation, RS485 behavior with and without `rts-gpio`, console output, and clock disable on remove.
