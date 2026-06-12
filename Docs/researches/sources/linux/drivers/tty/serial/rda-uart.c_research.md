# Research: sources/linux/drivers/tty/serial/rda-uart.c

## Purpose
Implements the RDA8810PL memory-mapped UART as a platform serial-core driver exposing up to three `ttyRDA` ports. It supports interrupt-driven RX/TX, termios programming, modem-control bits, optional console, and early console.

## Important APIs/Data Structures
`struct rda_uart_port` contains the `struct uart_port` and the UART clock. `rda_uart_ports[]` stores the active port objects for console lookup. Register helpers `rda_uart_read()` and `rda_uart_write()` wrap MMIO access. The `rda_uart_ops` table provides `tx_empty`, modem control, start/stop TX/RX, startup/shutdown, termios, request/release/config/verify, and type callbacks. Important data-path functions are `rda_uart_send_chars()`, `rda_uart_receive_chars()`, and `rda_interrupt()`.

## Control Flow
Module init registers `rda_uart_driver` and the platform driver. Probe derives the port id from the `serial` alias, validates the id, fetches memory and IRQ resources, gets the clock, fills `uart_port` fields, stores the port in `rda_uart_ports[]`, and calls `uart_add_one_port()`. Startup masks interrupts, requests the IRQ, enables the UART, and unmasks RX data/timeout interrupts. The IRQ handler clears `RDA_UART_IRQ_CAUSE`, drains RX on data/timeout causes, disables the TX-needed interrupt before filling TX, and pushes characters through tty flip buffers. Shutdown stops TX/RX and clears the UART enable bit.

## Dependencies
Depends on platform-device and OF matching, the common clock framework, serial core, tty flip buffers, MMIO helpers, and optional console/earlycon infrastructure. The OF compatible is `rda,8810pl-uart`; console support is gated by `CONFIG_SERIAL_RDA_CONSOLE`.

## Integration Points
Registers a `uart_driver` named `rda-uart` with device name `ttyRDA`. Console support uses `register_console()` at `console_initcall()`, `uart_console_write()`, and `uart_set_options()`. Early console is declared with `OF_EARLYCON_DECLARE(rda, "rda,8810pl-uart", ...)`. Platform removal unregisters the port and clears the global slot.

## Risks
TX FIFO readiness is inferred from status bits whose naming can be easy to misread; both normal TX and console polling spin until the hardware reports space. `rda_uart_tx_empty()` returns `TIOCSER_TEMT` when `RDA_UART_TX_FIFO_MASK` is set, so any hardware semantic mismatch would invert empty reporting. Termios only supports 7- or 8-bit characters and falls back from CS5/CS6. The baud rate is programmed by setting the UART clock to `baud * 8`, which depends on the clock provider accepting those rates. RX error state is sampled from the status register and applied to all bytes drained in that loop iteration.

## Test/Build Signals
Build coverage requires the RDA UART config and DT compatible. Runtime validation should include probe id bounds, nonzero clock rate, IRQ request success, RX timeout and RX data interrupts, TX-needed interrupt re-enabling, baud changes, CS7/CS8/parity/stop-bit modes, RTS/CTS and loopback controls, console writes, early console output, and clean remove with `rda_uart_ports[id]` cleared.
