# Research: sources/linux/drivers/tty/serial/sifive.c

## Purpose

`sifive.c` implements the Linux serial-core driver for the SiFive UART v0 IP block. The hardware is not 8250-compatible and intentionally supports a narrow feature set: 8-bit words, configurable stop bits, basic RX/TX FIFOs, interrupt watermarks, and a divisor-based baud generator. The driver exposes ports as `ttySIF`, supports OF probing, optional earlycon, optional serial console, console polling, clock-rate change handling, and suspend/resume through serial core.

## Important APIs/Data Structures

- Register definitions cover `TXDATA`, `RXDATA`, `TXCTRL`, `RXCTRL`, interrupt enable/status (`IE`/`IP`), and `DIV`.
- `struct sifive_serial_port` embeds `struct uart_port` and adds the device pointer, an interrupt-enable shadow (`ier`), cached baud rate, clock pointer, clock notifier, and console line-state tracking.
- `__ssp_readl()`/`__ssp_writel()` and early variants are the MMIO access layer.
- `__ssp_enable_txwm()`, `__ssp_disable_txwm()`, `__ssp_enable_rxwm()`, and `__ssp_disable_rxwm()` manage watermark interrupt bits through the shadowed `ier`.
- `sifive_serial_uops` is the serial-core operations table.
- `sifive_serial_uart_driver` is the `uart_driver`, with `SIFIVE_SERIAL_MAX_PORTS` slots and `ttySIF` device names.
- `sifive_serial_console_ports[]` maps console indices to probed driver ports when console support is enabled.

## Control Flow

Probe obtains the IRQ, maps the MMIO resource, enables the controller clock, reads the OF `serial` alias as the line number, allocates `struct sifive_serial_port`, fills `uart_port`, registers a clock notifier, programs the default divisor for 115200 baud, enables TX and RX in hardware, requests the IRQ, registers the port for console lookup, and calls `uart_add_one_port()`.

Runtime TX starts by enabling TX watermark interrupts. The IRQ handler reads `IP`, receives characters when RX watermark is pending, transmits buffered characters when TX watermark is pending, and exits through `uart_unlock_and_check_sysrq()`. RX reads up to the 8-byte FIFO depth, inserts normal characters unless SysRq consumes them, and pushes the flip buffer. TX uses `uart_port_tx_limited()` and writes bytes to `TXDATA`.

Startup enables RX watermark interrupts; shutdown disables RX and TX watermark interrupts. Termios enforces 8-bit words, strips unsupported parity and break input flags, programs one or two stop bits, computes a baud rate bounded by `uartclk / 16`, updates the divisor, updates serial timeout, and toggles RX enable based on `CREAD`.

Clock changes use a notifier. Before rate changes, the driver waits for the TX FIFO to empty and delays for a worst-case final frame; after rate changes, it updates `uartclk` and reprograms the divisor. Earlycon and console output poll for FIFO space and write directly to `TXDATA`; the console path uses nbcon atomic/threaded callbacks when configured.

## Dependencies

The driver depends on Linux clock APIs, OF/platform probing, MMIO helpers, IRQ APIs, serial core, tty flip buffers, console/earlycon infrastructure, and optional console polling. It expects OF compatibles `sifive,fu540-c000-uart` or `sifive,uart0` and a `serial` alias for normal probe.

## Integration Points

Serial-core integration is via `sifive_serial_uops` and `uart_add_one_port()`. OF integration is through `sifive_serial_of_match[]` and `OF_EARLYCON_DECLARE()`. Clock integration includes `devm_clk_get_enabled()` and `clk_notifier_register()` to keep baud programming synchronized with parent clock changes. Console integration registers `sifive_serial_console` at `console_initcall()` and maps probed ports into `sifive_serial_console_ports[]`.

## Risks

The hardware lacks parity, break generation/detection, non-8-bit word lengths, modem signals, and flow control; callers requesting those features only receive sanitized termios flags and one-time error logs. Probe requires a valid OF alias, so missing aliases prevent registration. The clock notifier cannot know exactly when the final shift-register frame has completed and uses a worst-case delay. Console support indexes a fixed eight-entry table, so alias bounds matter. The divisor macro `SIFIVE_SERIAL_DIV_DIV_MASK` is defined with `SIFIVE_SERIAL_IP_DIV_SHIFT`, while the file defines `SIFIVE_SERIAL_DIV_DIV_SHIFT`; if the mask is used by future code, that typo would become a build failure.

## Test/Build Signals

Build with `CONFIG_SERIAL_SIFIVE`, plus combinations of `CONFIG_SERIAL_SIFIVE_CONSOLE`, `CONFIG_SERIAL_EARLYCON`, and `CONFIG_CONSOLE_POLL`. Probe tests should verify MMIO mapping, clock acquisition, IRQ request, alias handling, and `ttySIF` registration. Runtime tests should cover basic RX/TX, interrupt-driven transmit wakeups, termios sanitization for unsupported modes, stop-bit changes, clock-rate changes, suspend/resume, earlycon output, and nbcon console output.
