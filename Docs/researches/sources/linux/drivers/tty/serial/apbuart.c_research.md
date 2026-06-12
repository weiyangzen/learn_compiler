# Research: sources/linux/drivers/tty/serial/apbuart.c

## Purpose

`apbuart.c` is the GRLIB/Gaisler APBUART serial driver. It scans Open Firmware nodes for APBUART devices, initializes static `uart_port` entries, exposes them as `ttyS*`, and provides interrupt-driven RX/TX plus optional console support for SPARC/LEON-style GRLIB systems.

## Important APIs/data structures

- `grlib_apbuart_ports[UART_NR]` stores the statically allocated serial ports.
- `grlib_apbuart_nodes[UART_NR]` records the matching OF node for each scanned port so platform probe can map the device to a line.
- `grlib_apbuart_driver` is the serial-core `uart_driver`, using `TTY_MAJOR` and minor `64`, with optional `grlib_apbuart_console`.
- `grlib_apbuart_ops` implements serial-core callbacks for interrupt control, startup/shutdown, termios, port config, and verification.
- Register and bit helpers come from `apbuart.h`: `UART_GET_*`, `UART_PUT_*`, `UART_STATUS_*`, and `UART_CTRL_*`.

## Control flow

Initialization calls `grlib_apbuart_configure()` to scan `apbuart_match` OF nodes, skip nodes with `ampopts == 0`, read `reg` and `freq`, ioremap the register block, set `uart_port` fields, and detect FIFO size by temporarily disabling TX and filling the FIFO. It then registers the `uart_driver` and the OF platform driver. Console init uses the same configure step before registering the console.

Platform probe finds the matching pre-scanned node, assigns the platform IRQ, calls `uart_add_one_port()`, flushes the FIFO, and logs the address/IRQ. Startup requests the IRQ and enables receiver, transmitter, RX interrupt, and TX interrupt bits. The IRQ handler locks the port, handles RX while data is ready, handles TX if ready, unlocks with sysrq handling, and returns handled.

RX reads the status/data register pair, updates counters, maps break/overrun/parity/frame conditions to TTY flags, honors ignore masks and sysrq, and pushes the flip buffer. TX writes `x_char` first, then consumes the xmit FIFO while the hardware is ready, waking writers below `WAKEUP_CHARS` and disabling TX interrupts when no more data remains. Termios computes the APBUART scaler, updates parity/flow-control bits, status masks, ignore masks, and timeout.

## Dependencies

The file depends on serial core, TTY flip buffers, OF device-tree APIs, platform driver APIs, raw I/O helpers from `apbuart.h`, interrupt APIs, console/sysrq support, and LEON/GRLIB-style firmware properties (`reg`, `freq`, `ampopts`).

## Integration points

It integrates with OF matching names `"GAISLER_APBUART"` and `"01_00c"`, serial core through `uart_add_one_port()`, console through `console_initcall()` and `uart_console_write()`, and platform driver binding through `grlib_apbuart_of_driver`. It shares all register definitions with `apbuart.h`.

## Risks

- `grlib_apbuart_configure()` both scans and maps devices and may be called from console and module init paths, so duplicate setup or ordering bugs are possible.
- FIFO-size probing deliberately writes test bytes with interrupts disabled; mistakes here can emit stray bytes or leave TX disabled.
- The code reads platform IRQ from `op->archdata.irqs[0]`, which is architecture-specific.
- Termios panics if `uart_get_baud_rate()` returns zero, making invalid clock/frequency data fatal.
- `apbuart_request_port()` contains an unreachable `return 0` after its real return; harmless, but a sign that resource handling should be reviewed cautiously.

## Test/build signals

Relevant build signals are `CONFIG_SERIAL_GRLIB_GAISLER_APBUART`, `CONFIG_SERIAL_GRLIB_GAISLER_APBUART_CONSOLE`, OF platform support, and the architecture definitions for platform IRQ data. Runtime signals include successful OF scan, correct `grlib_apbuart_driver.nr`, `ttyS*` registration, FIFO-size detection, IRQ-driven receive/transmit, console output, and clean module exit removing registered ports and unregistering the platform driver.
