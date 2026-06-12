# Research: sources/linux/drivers/tty/serial/ma35d1_serial.c

## Purpose
This file implements the Nuvoton MA35D1 UART serial driver. It manages up to seventeen UARTs, programs FIFO, baud, line control, modem flow control, console output, platform probe/remove, and simple suspend/resume state for console line zero.

## Important APIs and Data Structures
`struct uart_ma35d1_port` wraps `struct uart_port` with clock, cached interrupt/line/modem data, and console save fields. Ports are in `ma35d1serial_ports[MA35_UART_NR]`. Key surfaces are `ma35d1serial_ops`, `ma35d1serial_reg`, `ma35d1serial_driver`, `ma35d1_serial_of_match`, and optional `ma35d1serial_console`.

## Control Flow
Probe requires an OF node and `serial` alias, maps the UART register window with `ioremap()`, gets and enables the clock, sets `uartclk` for nonzero ports, gets IRQ, and registers the port. Startup resets FIFOs, clears interrupts, requests the IRQ, sets RX FIFO and RTS thresholds, configures timeout, and enables RX/time-out/buffer interrupts. The interrupt handler routes RX ready/time-out to `receive_chars()`, THR empty to `transmit_chars()`, and clears TX overflow. Termios builds LCR from cflags, computes `quot = uartclk / baud - 2`, updates status masks, toggles auto RTS/CTS for `CRTSCTS`, and writes baud and line control.

## Dependencies
The driver depends on platform devices, OF aliases and compatible `nuvoton,ma35d1-uart`, clocks, relaxed MMIO accessors, serial core, tty flip buffers, bitfield helpers, and optional console support. Console setup scans matching OF nodes and maps registers before normal probe.

## Integration Points
Serial devices are exposed as `ttyNVT` through `ma35d1serial_reg`. Serial core calls the UART operations for tty activity. Console code uses `uart_console_write()` and temporarily disables interrupts while printing. Platform PM uses serial-core suspend/resume and manually restores line zero hardware registers.

## Risks
Probe maps registers with unmanaged `ioremap()` and remove does not `iounmap()` the normal probe mapping. The probe error path calls `free_irq()` after `uart_add_one_port()` failure even the IRQ was only requested in startup, not probe. Console setup sets `p->port.line = 0` regardless of console index, which can confuse indexed console state. `receive_chars()` takes and releases `uart_port` lock around individual insertions instead of holding it for the whole drain.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_NUVOTON_MA35D1` and optional console configuration. Runtime signals include correct `serial` alias numbering, clock-enabled baud rates on non-console ports, RX/TX interrupt behavior, hardware CTS/RTS flow-control toggling with `CRTSCTS`, console output on `ttyNVT`, and suspend/resume preserving console line registers.
