# Research: sources/linux/drivers/tty/serial/lpc32xx_hs.c

## Purpose
This file implements the high-speed UART driver for NXP LPC32xx SoCs. It supports up to three memory-mapped HS UARTs, fixed 8N1 framing, interrupt-driven RX/TX, console output, platform probe/remove, and suspend/resume hooks.

## Important APIs and Data Structures
`struct lpc32xx_hsuart_port` wraps `struct uart_port`; instances live in the static `lpc32xx_hs_ports[MAX_PORTS]` array. `serial_lpc32xx_pops` provides serial-core operations, `lpc32xx_hs_reg` registers tty devices named `ttyTX`, and the optional `lpc32xx_hsuart_console` provides console output. The helper `__serial_get_clock_div()` computes the closest HS UART rate divisor.

## Control Flow
Probe consumes memory and IRQ resources, fills the next static port slot, puts the block in loopback by default, and calls `uart_add_one_port()`. Startup flushes the FIFO, clears pending interrupts, initializes rate/control registers, exits loopback, requests the IRQ, and enables RX/error interrupts. The interrupt handler acknowledges break, frame, overrun, RX timeout/trigger, and TX events; RX drains FIFO words until the empty bit appears and TX fills while FIFO level is below threshold. Termios forces 8 data bits, no parity, one stop bit, disables several unsupported cflags, writes the divisor, and updates timeout.

## Dependencies
The driver depends on platform resources, OF compatible `nxp,lpc3220-hsuart`, LPC32xx loopback helper APIs from `<linux/soc/nxp/lpc32xx-misc.h>`, MMIO accessors, serial core, tty flip buffers, sysrq support, and optional console support.

## Integration Points
Serial core drives `serial_lpc32xx_pops`; console setup uses the same port array and ensures loopback is disabled. Platform PM delegates to `uart_suspend_port()` and `uart_resume_port()`. The hardware is integrated with SoC-level loopback control rather than pure UART-local registers.

## Risks
Ports are assigned by probe order through `uarts_registered`, not by devicetree alias, so numbering can shift with device order. Remove does not decrement `uarts_registered`, limiting reprobe behavior. Unsupported termios bits are forcibly cleared, which is correct for the hardware but can surprise callers expecting parity or flow control. FIFO flushing uses a fixed read limit.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_HS_LPC32XX` and optional console configuration. Runtime signals include `ttyTX` registration for up to three ports, working RX timeout and trigger interrupts, correct loopback disable on startup and enable on shutdown, stable console output with NMI watchdog touch, and suspend/resume preserving serial-core state.
