# Research: sources/linux/drivers/tty/serial/owl-uart.c

## Purpose

`owl-uart.c` implements the Actions Semi Owl family UART driver. It provides a platform/OF serial-core driver, normal and early console support, interrupt-driven receive and transmit, modem-loopback/CTS reporting, clock-based baud configuration, and support for SoC-specific FIFO sizes.

## Important APIs and Data Structures

`struct owl_uart_port` embeds `struct uart_port` and stores the UART clock. `struct owl_uart_info` carries per-compatible data, currently the transmit FIFO size for S500 and S900 families. `owl_uart_ports[]` stores registered ports for console lookup, with `OWL_UART_PORT_NUM` allowing seven ports.

The register model is small: `OWL_UART_CTL`, `OWL_UART_RXDAT`, `OWL_UART_TXDAT`, and `OWL_UART_STAT`. Helper functions `owl_uart_read()` and `owl_uart_write()` wrap `readl()` and `writel()`. `owl_uart_ops` is the serial-core callback table, and `owl_uart_driver` registers the tty device name `ttyOWL`.

## Control Flow

Module initialization registers the UART driver, then the platform driver. `owl_uart_probe()` obtains the OF alias id, compatible data, MMIO resource, IRQ, and clock; enables the clock; fills `struct uart_port`; records the port in `owl_uart_ports[]`; and calls `uart_add_one_port()`.

`owl_uart_startup()` requests the IRQ, clears pending RX/TX/error bits, enables RX/TX interrupts, and enables the UART. `owl_uart_irq()` locks the port, checks pending RX and TX interrupt bits, calls `owl_uart_receive_chars()` and `owl_uart_send_chars()`, clears pending bits, then unlocks and checks sysrq state.

Receive handling switches the data path to RX, drains the FIFO until `OWL_UART_STAT_RFEM`, updates error and RX counters, prepares sysrq characters, and inserts tty flip characters. Transmit handling uses `uart_port_tx()` while the TX FIFO is not full. `owl_uart_set_termios()` programs data bits, stop bits, parity, hardware flow control, clock rate, status masks, and timeout.

## Dependencies

The file depends on Linux platform devices, OF matching, clocks, MMIO, serial core, console support, tty flip buffers, and `readl_poll_timeout_atomic()` for poll-mode TX. It uses `GENMASK()` and `BIT()` register definitions for Owl-specific UART control and status fields.

Configuration-sensitive code includes `CONFIG_SERIAL_OWL_CONSOLE` and `CONFIG_CONSOLE_POLL`. Early console support is declared with `OF_EARLYCON_DECLARE(owl, "actions,owl-uart", ...)`.

## Integration Points

The platform driver binds to `actions,s500-uart` and `actions,s900-uart`. OF aliases named `serial` determine `port.line`. The console path uses `owl_uart_console`, `console_initcall()`, and `uart_console_device`; early boot output uses the earlycon declaration.

The serial core interacts through `owl_uart_ops`, especially startup/shutdown, termios, TX/RX control, modem control, port mapping, and optional polling callbacks.

## Risks

Baud changes are implemented by setting the UART clock rate to `baud * 8`; this assumes the clock provider supports the requested rates. `owl_uart_probe()` enables the clock before `uart_add_one_port()`, and the remove path disables it, so error paths after clock enable must keep the clock balanced.

The receive status only exposes a generic RX error/status bit, so the driver maps some conditions to parity/frame accounting without finer hardware distinction. Console write busy-waits for FIFO drain and temporarily disables interrupts, which is expected for console paths but sensitive during oops handling. Port id validation depends on OF aliases being present and within the seven-port range.

## Test and Build Signals

Build coverage should include `CONFIG_SERIAL_OWL`, `CONFIG_SERIAL_OWL_CONSOLE`, `CONFIG_CONSOLE_POLL`, and OF-enabled builds. Device-tree tests should cover both S500 and S900 compatibles to verify FIFO sizing.

Runtime signals include successful clock enable and nonzero clock rate, `uart_add_one_port()` success, RX interrupt delivery, TX interrupt wakeups, termios changes for 5/6/7/8 data bits, parity variants including mark/space, CRTSCTS behavior, console output, earlycon output, and probe failure cleanup for missing memory, IRQ, clock, or duplicate port id.
