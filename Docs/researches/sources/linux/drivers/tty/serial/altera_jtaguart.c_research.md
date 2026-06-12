# Research: sources/linux/drivers/tty/serial/altera_jtaguart.c

## Purpose
This file implements the Altera JTAG UART serial driver. It exposes the JTAG UART as a single `ttyJ` serial port, supports interrupt-driven RX/TX through the serial core, and optionally provides normal console and early console output for device tree systems.

## Important APIs And Data Structures
- Register definitions cover the 8-byte data/control register window, including data valid, RX available, read interrupt, write interrupt, activity, and write-space fields.
- `altera_jtaguart_tx_space()` reads write-space from the control register using `FIELD_GET()`.
- `altera_jtaguart_ops` implements `struct uart_ops` for transmit empty, modem-control stubs, start/stop TX, stop RX, startup/shutdown, termios preservation, type/config/verify, and no-op resource management.
- `altera_jtaguart_ports[1]` is a static single-port array. `ALTERA_JTAGUART_MAXPORTS` is fixed to 1.
- Console support uses `ttyJ`, `ALTERA_JTAGUART_MAJOR`, `ALTERA_JTAGUART_MINOR`, `altera_jtaguart_console_putc()`, and `OF_EARLYCON_DECLARE()` for `"altr,juart-1.0"`.
- Platform probing accepts either resources or legacy platform data from `struct altera_jtaguart_platform_uart`.

## Control Flow
Module init registers the `uart_driver` and then the platform driver. Probe resolves the single port index, obtains MMIO base and IRQ from platform resources or platform data, maps the 8-byte register window, initializes the `uart_port`, and calls `uart_add_one_port()`. Startup requests the IRQ and enables RX interrupts by writing the control mask. The interrupt handler reads pending read/write interrupt bits masked by `read_status_mask`, drains RX while data is valid, and fills TX while write space is available. Shutdown clears the mask and frees the IRQ. Remove unregisters the port and unmaps MMIO.

Console writes busy-wait for write space unless `CONFIG_SERIAL_ALTERA_JTAGUART_CONSOLE_BYPASS` is enabled, in which case lack of activity can cause output to be skipped rather than blocking forever.

## Dependencies
- Linux serial core, tty flip buffers, console support, platform bus, OF matching, MMIO, and interrupt APIs.
- Altera platform data and major/minor definitions from `<linux/altera_jtaguart.h>`.
- Kconfig symbols `SERIAL_ALTERA_JTAGUART`, `SERIAL_ALTERA_JTAGUART_CONSOLE`, and `SERIAL_ALTERA_JTAGUART_CONSOLE_BYPASS`.

## Integration Points
- Built as `altera_jtaguart.o` from the top-level serial Makefile.
- Device tree compatibles include `"ALTR,juart-1.0"` and `"altr,juart-1.0"` for platform binding; earlycon declares lowercase `"altr,juart-1.0"`.
- Registers `/dev/ttyJ*` through a dedicated `uart_driver` rather than using ttyS or 8250 infrastructure.
- Uses serial core helpers such as `uart_port_tx_limited()`, `uart_insert_char()`, `uart_console_write()`, and sysrq handling.

## Risks
- Only one port is supported; additional platform devices with IDs beyond zero fail.
- Termios changes are ignored by copying old hardware settings back, which is correct for JTAG transport but can surprise generic serial users.
- Console output can block indefinitely waiting for write space unless bypass mode is enabled.
- Probe calls `uart_add_one_port()` without checking its return value, so add-port failures are not propagated.
- No `platform_set_drvdata()` is used; remove recomputes the port index and assumes it still maps to the same static slot.

## Test/Build Signals
- Build signal: `CONFIG_SERIAL_ALTERA_JTAGUART` builds the driver; console and earlycon code compile only with `CONFIG_SERIAL_ALTERA_JTAGUART_CONSOLE`.
- Runtime signal: a bound device should register a `ttyJ0` port with `PORT_ALTERA_JTAGUART`.
- Runtime signal: RX interrupt tests should show data insertion while `RVALID` remains set; TX tests should honor the write-space field.
- Runtime signal: console bypass mode should skip output when activity is absent instead of hanging.
