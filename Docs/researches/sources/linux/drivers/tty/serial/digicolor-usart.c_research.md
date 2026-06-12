# Research: sources/linux/drivers/tty/serial/digicolor-usart.c

## Purpose
This file implements the serial-core driver for Conexant Digicolor USART ports. It supports up to three `ttyS` ports, interrupt-driven TX/RX, a delayed-work RX polling workaround for FIFO threshold limitations, and a serial console.

## Important APIs and Data Structures
`struct digicolor_port` embeds `struct uart_port` and a `delayed_work` item used to poll RX FIFO state. `digicolor_ports[DIGICOLOR_USART_NR]` stores console-visible port pointers. Register macros define enable/control/status/configuration, baud divisor, FIFO, and interrupt registers. `digicolor_uart_ops` supplies serial-core callbacks.

## Control Flow
Probe requires a devicetree node and a valid `serial` alias, maps MMIO, obtains the clock and IRQ, initializes the port, installs delayed work, requests the IRQ, and adds the UART port. Startup enables the block, performs a soft reset, enables FIFO mode and RX/TX interrupts, enables RX/TX, and schedules periodic RX polling. The IRQ handler clears RX/TX interrupt flags and invokes RX/TX handlers based on interrupt status. RX drains `UA_EMI_REC` until FIFO empty, updates error counters, filters ignored status, and inserts characters. TX drains xmit FIFO until TX FIFO full and disables TX interrupts when idle. Shutdown disables the block and cancels delayed work.

## Dependencies
The driver depends on serial core, TTY flip buffers, platform resources, OF aliases and compatible matching, clocks, MMIO byte accessors, workqueues, and optional console support.

## Integration Points
The platform driver matches `"cnxt,cx92755-usart"`. The serial driver is named `"digicolor-usart"` and exposes `ttyS` devices for up to three aliases. Console setup uses the global `digicolor_ports` table and `uart_set_options()`. The RX polling worker forces an RX interrupt by writing `UA_INT_RX` to `UA_INTFLAG_SET` when bytes are pending but the hardware threshold did not interrupt.

## Risks
The hardware cannot interrupt below a half-FIFO RX threshold, so low-volume RX depends on 100 ms delayed polling. Break control and modem-control output are empty, and `get_mctrl()` reports only CTS. The driver does not clear `digicolor_ports[index]` on remove, so console paths must not use removed ports. Baud programming avoids fractional divisors by constraining valid baud rates.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_CONEXANT_DIGICOLOR` and optional `CONFIG_SERIAL_CONEXANT_DIGICOLOR_CONSOLE`. Runtime signals include successful devicetree alias lookup, clock-derived `uartclk`, IRQ delivery for TX/RX, delayed RX polling for sparse input, correct termios frame/baud programming, and console output that waits for `UA_STATUS_TX_READY`.
