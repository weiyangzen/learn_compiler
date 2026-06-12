# Research: sources/linux/drivers/tty/serial/pxa.c

## Purpose

`pxa.c` implements the legacy PXA/MMP UART serial driver as a platform driver separate from 8250. It provides serial-core integration for up to four PXA-style UART ports, interrupt-driven RX/TX, modem control, console and polling support, clock management, OF alias probing, and PXA-specific errata handling.

## Important APIs and Data Structures

`struct uart_pxa_port` embeds `struct uart_port` and stores cached interrupt, line-control, and modem-control registers, a saved break flag, a clock pointer, and a short port name. `serial_pxa_ports[]` stores up to four ports for console lookup. `serial_pxa_pops` is the serial-core callback table, and `serial_pxa_reg` registers the tty driver as `ttyS` with major `TTY_MAJOR` and minor 64.

Register access is through `serial_in()` and `serial_out()`, which apply the PXA register stride by shifting offsets by two. The driver uses standard UART register definitions with PXA-specific FIFO trigger constants such as `UART_FCR_PXAR1`, `UART_FCR_PXAR8`, and `UART_FCR_PXAR32`.

## Control Flow

`serial_pxa_init()` registers the UART driver and then the platform driver with `device_initcall()`. `serial_pxa_probe()` obtains memory and IRQ resources, allocates `struct uart_pxa_port`, gets and prepares the clock, fills `struct uart_port`, derives the line number from OF `serial` alias or platform id, maps MMIO, stores the port in `serial_pxa_ports[]`, calls `uart_add_one_port()`, and stores driver data.

`serial_pxa_startup()` enables the clock, clears FIFOs and status, requests the IRQ, enables UART/RX/TX-related interrupt bits, and initializes modem-control state. `serial_pxa_irq()` reads IIR/LSR/MSR status, dispatches RX, TX, and modem-status handling, and returns whether it handled the interrupt.

`receive_chars()` drains RX while data is ready, temporarily disables receiver timeout interrupt as a PXA27x errata workaround, accounts for break/parity/frame/overrun errors, handles sysrq and break, inserts tty chars, pushes the flip buffer, and reenables timeout interrupt. `transmit_chars()` uses `uart_port_tx_limited()` to fill about half the FIFO. `serial_pxa_set_termios()` computes divisor, LCR, FIFO trigger, status masks, modem status interrupts, hardware flow control, and timeout.

## Dependencies

The file depends on platform devices, OF, clocks, serial core, tty flip buffers, console/sysrq support, interrupts, MMIO mapping, and standard UART register definitions. Power management uses `uart_suspend_port()` and `uart_resume_port()` when `CONFIG_PM` is enabled.

Optional sections depend on `CONFIG_SERIAL_PXA_CONSOLE` and `CONFIG_CONSOLE_POLL`. Device-tree matching supports `mrvl,pxa-uart` and `mrvl,mmp-uart`.

## Integration Points

The platform driver name is `pxa2xx-uart`, and OF aliases named `serial` determine line numbers for device-tree platforms. The serial-core integration point is `serial_pxa_pops`; console integration uses `serial_pxa_console` and the global port array.

The clock is prepared at probe time and enabled/disabled in the serial-core PM callback `serial_pxa_pm()`. System suspend/resume delegates to serial core through `serial_pxa_suspend()` and `serial_pxa_resume()`.

## Risks

The driver maps PXA UARTs to legacy `ttyS` numbering, which can conflict with other serial drivers if platform configuration is wrong. There is no remove callback, so this driver assumes non-hotpluggable platform UARTs. `serial_pxa_verify_port()` always rejects user modifications, which is intentional but limits runtime reconfiguration.

RX handling contains PXA27x errata-specific interrupt masking; changing it can reintroduce receiver timeout issues. Termios programming reads back DLL as an errata check and warns if it does not match. Clock enable/disable is split across startup, PM callback, and suspend/resume paths, so clock imbalance is a regression risk.

## Test and Build Signals

Build coverage should include `CONFIG_SERIAL_PXA`, `CONFIG_SERIAL_PXA_CONSOLE`, `CONFIG_CONSOLE_POLL`, `CONFIG_PM`, and OF-enabled platforms. Device-tree tests should cover both `mrvl,pxa-uart` and `mrvl,mmp-uart`, with valid `serial` aliases and IRQ/memory resources.

Runtime validation should cover probe, console setup and write, RX data including break/parity/frame/overrun errors, TX FIFO draining and wakeups, modem status interrupts, CTS/RTS/DTR loopback behavior, termios baud and flow-control changes, PXA FIFO trigger selection across baud ranges, suspend/resume, and clock PM transitions.
