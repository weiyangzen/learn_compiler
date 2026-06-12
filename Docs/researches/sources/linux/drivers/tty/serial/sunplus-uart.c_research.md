# Research: sources/linux/drivers/tty/serial/sunplus-uart.c

## Purpose
This file implements the Sunplus SP7021 UART serial driver. It handles a non-8250-compatible but 8250-like register block, providing normal UART operation, console and early console support, console polling, suspend/resume hooks, clocks, reset control, and devicetree probing.

## Important APIs and Data Structures
`struct sunplus_uart_port` wraps `struct uart_port` with a clock and reset control. Register offsets and bit masks describe data, line status, modem status/control, divisor, interrupt status/control, and FIFO residue registers. `sunplus_uart_ops` supplies the serial-core callbacks, `sunplus_uart_driver` registers `ttySUP`, and optional console state is held in `sunplus_console_ports[]`.

## Control Flow
Probe obtains the serial alias, clock, reset, MMIO resource, IRQ, UART clock rate, and static FIFO size, deasserts reset, records console ports, and adds the UART port. Startup requests the IRQ and enables RX interrupts. The IRQ handler reads interrupt status, receives characters while RX data is present, transmits while TX space is available, and checks sysrq. Termios computes the Sunplus divisor split into extension, low, and high fields, programs data bits, stop bits, parity, timeouts, read and ignore masks, and flushes RX when `CREAD` is cleared. TX starts by enabling TX interrupts and stops when FIFO data is drained.

## Dependencies
The file depends on platform devices, devicetree aliases and compatibles, clocks, reset controller APIs, MMIO accessors, serial core, tty flip buffers, console and earlycon infrastructure, polling helpers, and standard 8250-style UART register flag definitions.

## Integration Points
The driver binds `sunplus,sp7021-uart`, creates up to five `ttySUP` ports, uses `serial` aliases for line numbering, and supports `CONFIG_SERIAL_SUNPLUS_CONSOLE`, `CONFIG_SERIAL_EARLYCON`, and `CONFIG_CONSOLE_POLL`. It integrates with system sleep PM by suspending/resuming non-console ports.

## Risks
The interrupt status register clears low status bits on read, so interrupt handling and register writes must preserve the documented bit split. `sunplus_tx_empty()` tests `UART_LSR_TEMT` against the Sunplus LSR layout, so register compatibility assumptions matter. Divisor calculation uses a custom formula and must avoid off-by-one errors at high baud rates. Probe requires a valid alias in the limited range. `CREAD` clearing flushes RX via the residue register and drops incoming data intentionally.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_SUNPLUS`, optional console, earlycon, and poll-console paths. Runtime signals include `ttySUP*` registration, working RX/TX interrupts, correct divisor programming over common baud rates, console and early console output, suspend/resume of non-console ports, modem-control loopback bits, break generation, and clean reset/clock resource handling.
