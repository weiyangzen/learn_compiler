# Research: sources/linux/drivers/tty/serial/pic32_uart.c

## Purpose

`pic32_uart.c` implements the Microchip PIC32 integrated UART serial driver. It provides an OF platform driver for up to six UARTs, each with separate fault, RX, and TX interrupts, serial-core callbacks, optional console registration, CTS GPIO handling for hardware-flow-control status, and clock-driven baud programming.

## Important APIs and Data Structures

`struct pic32_sport` embeds `struct uart_port` and stores the UART index, three IRQ numbers and names, TX IRQ enable tracking, optional CTS GPIO, clock, and device pointer. `pic32_sports[]` stores per-index ports for console lookup.

The register model includes `PIC32_UART_MODE`, `PIC32_UART_STA`, `PIC32_UART_TX`, `PIC32_UART_RX`, and `PIC32_UART_BRG`. Register writes use PIC32 platform helper offsets such as `PIC32_SET()` and `PIC32_CLR()` from `linux/platform_data/pic32.h`. `pic32_uart_ops` exposes the serial-core callbacks, and `pic32_uart_driver` registers tty devices as `ttyPIC`.

## Control Flow

`pic32_uart_init()` is registered with `arch_initcall()`. It registers the UART driver and then the platform driver. `pic32_uart_probe()` reads the `serial` alias, memory resource, three IRQs from OF, clock, and optional CTS GPIO; fills `struct uart_port`; records the port in `pic32_sports[]`; and calls `uart_add_one_port()`.

`pic32_uart_startup()` enables the clock, clears and disables the UART, programs a default baud divisor, allocates names for the three IRQs, requests fault/RX/TX interrupts with no auto-enable, configures RX/TX interrupt trigger selection, enables the UART, and enables RX interrupts. TX interrupts are enabled and disabled through `pic32_uart_irqtxen()` to avoid IRQ-depth imbalance.

RX handling in `pic32_uart_do_rx()` drains up to the RX FIFO depth, clears overrun by resetting the status bit, updates parity/frame/overrun counters, handles sysrq characters, and inserts tty flip data. TX handling in `pic32_uart_do_tx()` sends `x_char` or queued tty data until the FIFO is full or the bounded loop reaches the FIFO depth, then disables TX IRQs when the queue is empty. Termios setup disables the UART while changing stop bits, parity, flow-control mode, baud divisor, timeout, and encoded baud.

## Dependencies

The file depends on OF, OF IRQ mapping, platform devices, clocks, GPIO descriptors, serial core, tty flip buffers, console support, delays, and PIC32-specific set/clear register offset macros. It is device-tree-oriented and expects three interrupts per UART.

Build-time branches are mainly `CONFIG_SERIAL_PIC32_CONSOLE`. The platform driver's bind attributes are suppressed when `CONFIG_SERIAL_PIC32` is built in.

## Integration Points

Device-tree matching uses `microchip,pic32mzda-uart`. OF aliases named `serial` set the UART line number, and OF interrupt indices 0, 1, and 2 map to fault, RX, and TX. The optional `cts` GPIO participates in `get_mctrl()` and CRTSCTS decision-making.

Console integration uses `pic32_console`, `console_initcall()`, and a late `core_initcall()` fallback registration. Serial core uses `pic32_uart_ops` for all tty-facing behavior.

## Risks

The driver requires exactly three valid interrupts per port; a missing or incorrectly ordered IRQ can break RX/TX/fault behavior. TX interrupt enable state is manually tracked, so imbalance in `enable_irq()` and `disable_irq_nosync()` would cause interrupt-depth problems.

Startup allocates IRQ names dynamically and has several unwind labels; failure paths must avoid freeing unrequested IRQs or leaked names. Termios forces `CS8` and clears `CMSPAR`, so callers asking for other character sizes or mark/space parity will be normalized. Clock rate drives divisor computation, and a bad clock rate produces bad baud programming.

## Test and Build Signals

Build coverage should include `CONFIG_SERIAL_PIC32`, `CONFIG_SERIAL_PIC32_CONSOLE`, OF, GPIO, and clock support. Device-tree validation should confirm `serial` aliases, three IRQ cells, memory resources, and optional `cts-gpios`.

Runtime tests should cover probe/remove, default startup baud, RX interrupt with parity/frame/overrun status, TX interrupt enable/disable transitions, console output, clock enable/disable balance, termios baud changes, CRTSCTS with and without CTS GPIO, break control, and shutdown freeing all three IRQs and their allocated names.
