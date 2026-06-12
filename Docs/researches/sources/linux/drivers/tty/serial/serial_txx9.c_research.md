# Research: sources/linux/drivers/tty/serial/serial_txx9.c

## Purpose

`serial_txx9.c` implements the Linux serial-core driver for Toshiba TX39/TX49/TXX9 internal SIO controllers and, when PCI is enabled, the Toshiba TC86C001 SIO function. It exposes the hardware as either `ttyTX` or standard-style `ttyS` devices depending on `CONFIG_SERIAL_TXX9_STDSERIAL`, supports optional serial console and console polling, and registers both platform and PCI entry points around a shared `uart_driver`.

## Important APIs/Data Structures

- Register definitions cover the TXX9 line control, DMA/interrupt status, FIFO control, flow control, baud-rate, TX FIFO, and RX FIFO registers. The driver accesses them through `sio_in()`, `sio_out()`, `sio_mask()`, and `sio_set()`, switching between memory-mapped I/O and port I/O based on `uart_port.iotype`.
- `serial_txx9_ports[UART_NR]` is the global port table. `UART_NR` comes from `CONFIG_SERIAL_TXX9_NR_UARTS`.
- `serial_txx9_pops` is the `uart_ops` implementation. It supplies TX/RX control, modem control, break control, startup/shutdown, termios programming, PM, resource management, type reporting, and optional poll hooks.
- `serial_txx9_reg` is the `uart_driver`, with fixed major/minor values determined by the `CONFIG_SERIAL_TXX9_STDSERIAL` mode.
- `early_serial_txx9_setup()` lets board code seed a `uart_port` before normal driver registration.
- The platform path uses `serial_txx9_probe()` plus `serial_txx9_register_port()`. The PCI path, behind `ENABLE_SERIAL_TXX9_PCI`, uses `pciserial_txx9_init_one()`.

## Control Flow

Initialization registers the UART driver, allocates a synthetic platform device, registers any already-known boot ports, registers the platform driver, and optionally registers the PCI driver. Platform probe consumes an array of `uart_port` platform data terminated by `uartclk == 0`, copies each port template, and registers it into the global port table. PCI probe enables the PCI device, builds a port using BAR 1 port I/O, assigns a fixed 66.67 MHz UART clock, and registers it.

Open/startup resets FIFOs, clears interrupts, requests a shared IRQ, restores modem-control state, enables RX/TX, and enables receive interrupts. `serial_txx9_interrupt()` loops up to `PASS_LIMIT`, reading `SIDISR`, filtering TX status if TX interrupt enable is off, receiving characters on `RDIS`, transmitting on `TDIS`, clearing handled status, and returning `IRQ_HANDLED` if any pass did work.

Receive flow reads `SIRFIFO`, updates `icount`, handles break/parity/frame/overrun conditions, honors `read_status_mask` and `ignore_status_mask`, passes SysRq/break to serial core helpers, and inserts data with `uart_insert_char()`. Transmit flow delegates to `uart_port_tx_limited()` with the 8-byte TX FIFO depth. Shutdown disables interrupts, restores modem state, clears break, resets FIFOs for non-console ports, disables RX/TX, and frees the IRQ.

Termios flow normalizes unsupported modem and character modes, computes the baud divisor using serial core helpers, configures 7/8-bit word length, stop bits, parity, FIFO trigger levels, input-error masks, raw-mode ignore masks, optional CTS flow control, the line control register, and the baud generator.

## Dependencies

The file depends on Linux serial core, tty flip buffers, IRQ APIs, I/O port and MMIO helpers, platform device registration, PCI registration, and `asm/txx9/generic.h` for platform-specific declarations. Console support depends on `CONFIG_SERIAL_TXX9_CONSOLE`; poll hooks depend on `CONFIG_CONSOLE_POLL`; PCI support depends on `CONFIG_PCI`.

## Integration Points

The primary integration contract is `struct uart_ops` and `struct uart_driver`. Board/platform integration provides `struct uart_port` templates as platform data or calls `early_serial_txx9_setup()`. PCI integration is limited to the Toshiba TC86C001 miscellaneous device ID. Console integration uses `console_initcall()` and `uart_console_write()`. PM integration calls `uart_suspend_port()` and `uart_resume_port()` for platform and PCI devices.

## Risks

The driver uses a global fixed-size port table, so bad platform data or too few configured UART slots can cause registration failure. PCI setup assumes BAR 1 and a fixed clock rate. The hardware has a documented TX4925 soft-reset bus-error workaround, making reset sequencing sensitive. RX overrun handling temporarily mutates `ignore_status_mask` to discard the next buffered character; changes here can easily affect raw-mode and error-reporting behavior. Resource handling spans boot ports, platform ports, and PCI ports, so matching/removal paths must preserve `uart_match_port()` semantics.

## Test/Build Signals

Build coverage should include `CONFIG_SERIAL_TXX9`, optional `CONFIG_SERIAL_TXX9_CONSOLE`, optional `CONFIG_CONSOLE_POLL`, and a `CONFIG_PCI` build to cover the PCI driver table and PM hooks. Runtime signals include successful `uart_register_driver()`, platform/PCI port registration, IRQ handling for RX/TX, `ttyTX` or `ttyS` node creation, serial console output if configured, and suspend/resume without losing port settings. The code is hardware-specific, so meaningful functional tests require TXX9 or TC86C001-compatible hardware or an accurate MMIO/PIO model.
