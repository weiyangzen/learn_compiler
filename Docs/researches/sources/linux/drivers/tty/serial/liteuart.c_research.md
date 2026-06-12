# Research: sources/linux/drivers/tty/serial/liteuart.c

## Purpose
This file implements the LiteX LiteUART serial driver. It supports simple 8-bit LiteX CSR registers, optional hardware IRQs, timer polling fallback, serial-core operations, normal console output, and early console output.

## Important APIs and Data Structures
`struct liteuart_port` contains a `struct uart_port`, polling `timer_list`, and cached IRQ enable register. Ports are tracked in `liteuart_array`, an xarray that allocates line numbers or binds devicetree aliases. Main APIs are `liteuart_ops`, `liteuart_driver`, `liteuart_platform_driver`, and optional `liteuart_console`.

## Control Flow
Probe allocates a port, maps the CSR region, optionally gets an IRQ, picks a serial alias or free xarray slot, initializes `uart_port`, and registers it. Startup requests the IRQ when available, enables RX events, and otherwise arms a polling timer. The IRQ handler masks pending events with the cached enable bits, drains RX while `RXEMPTY` is clear, and sends TX bytes while `TXFULL` is clear. Shutdown disables event bits and frees the IRQ or deletes the timer. Termios only records baud-derived timeout because LiteUART itself does not program framing or baud here.

## Dependencies
The file depends on LiteX CSR helpers `litex_read8()` and `litex_write8()`, platform resources, optional devicetree aliases, serial core, tty flip buffers, timers, xarray allocation, and optional console/earlycon infrastructure.

## Integration Points
Devicetree compatible `litex,liteuart` binds the platform driver and earlycon. Serial devices appear as `ttyLXU`. Console setup resolves the port from `liteuart_array`; early console writes directly with the same putchar path. Systems without a usable IRQ rely on `uart_poll_timeout()` timer scheduling.

## Risks
The polling timer calls `liteuart_interrupt(0, port)`, but the interrupt handler expects its data argument to be `struct liteuart_port *`; that mismatch can break polling fallback. `liteuart_shutdown()` frees IRQs with `free_irq(port->irq, port)` while startup requested with `uart`, so the dev_id does not match. The hardware lacks modem and error status, so carrier is always reported asserted and RX overrun/parity/framing cannot be surfaced.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_LITEUART`, `CONFIG_SERIAL_LITEUART_MAX_PORTS`, and optional console support. Runtime signals include successful xarray line allocation, RX/TX operation with real IRQs, explicit validation of no-IRQ polling fallback, correct teardown without IRQ dev_id warnings, and console/earlycon output on `litex,liteuart`.
