# Research: sources/linux/drivers/tty/serial/altera_uart.c

## Purpose
This file implements the Altera softcore UART serial driver. It registers one or more `ttyAL` ports backed by Altera UART MMIO registers, supports interrupt-driven or timer-polled operation, handles baud divisor programming, implements basic modem/control behavior, and optionally provides console and early console support.

## Important APIs And Data Structures
- Register definitions cover RXDATA, TXDATA, STATUS, CONTROL, DIVISOR, and EOP over a 32-byte window.
- Status/control masks represent parity, frame, break, overrun, TX ready, RX ready, exception, CTS, RTS, TX break, and EOP conditions.
- `struct altera_uart` wraps `struct uart_port` with a polling timer, local modem signal copy, and interrupt-mask mirror `imr`.
- `altera_uart_ops` implements the serial core callbacks, including optional `poll_get_char` and `poll_put_char` under `CONFIG_CONSOLE_POLL`.
- `altera_uart_ports[CONFIG_SERIAL_ALTERA_UART_MAXPORTS]` is a compile-time static port array.
- Console support uses `ttyAL`, major 204, minor 213, default baud from `CONFIG_SERIAL_ALTERA_UART_BAUDRATE`, and earlycon compatible `"altr,uart-1.0"`.

## Control Flow
Module init registers the `uart_driver` followed by the platform driver. Probe chooses an ID from `pdev->id` or scans for a free slot when `id == -1`, obtains MMIO base and optional IRQ from resources or platform data, gets `uartclk` from platform data or the `clock-frequency` property, maps registers, initializes the `uart_port`, and adds the port. Startup uses an IRQ when present, otherwise starts a timer that periodically calls the interrupt handler. It enables RX-ready interrupts in `imr`. The interrupt handler masks STATUS by `imr`, drains RX on RRDY, and transmits on TRDY.

Termios handling computes a baud divisor from `uartclk / baud`, updates serial timeouts, writes the divisor register, and reports the selected baud back to termios. Shutdown disables interrupts and either frees the IRQ or deletes the polling timer. Remove unregisters the port, clears its mapbase, and unmaps MMIO.

## Dependencies
- Linux serial core, tty flip buffers, timers, interrupts, console APIs, platform bus, OF properties, and MMIO.
- Altera platform data from `<linux/altera_uart.h>`.
- Kconfig symbols `SERIAL_ALTERA_UART`, `SERIAL_ALTERA_UART_MAXPORTS`, `SERIAL_ALTERA_UART_BAUDRATE`, and `SERIAL_ALTERA_UART_CONSOLE`.

## Integration Points
- Built as `altera_uart.o` from the top-level serial Makefile.
- Device tree compatibles include `"ALTR,uart-1.0"` and `"altr,uart-1.0"`; earlycon declares `"altr,uart-1.0"`.
- Registers dedicated `/dev/ttyAL*` devices via a standalone `uart_driver`.
- Supports legacy platform data override for mapbase, IRQ, clock, and bus shift.
- Can operate without an IRQ by polling through a timer based on `uart_poll_timeout()`.

## Risks
- `read_status_mask` and `ignore_status_mask` are called out as incomplete for termios-driven parity/break ignore behavior.
- Probe calls `uart_add_one_port()` without checking its return value.
- Static port slots require correct `CONFIG_SERIAL_ALTERA_UART_MAXPORTS`; too small a value rejects devices.
- Timer polling works but increases latency and CPU wakeups compared with IRQ mode.
- `altera_uart_update_ctrl_reg()` masks interrupt bits when no IRQ is present; changes to `imr` must preserve the non-IRQ behavior.

## Test/Build Signals
- Build signal: `CONFIG_SERIAL_ALTERA_UART` builds the driver; `CONFIG_SERIAL_ALTERA_UART_CONSOLE` compiles console and earlycon paths.
- Runtime signal: platform or DT probing should register `ttyAL*` devices up to the configured max port count.
- Runtime signal: baud changes should write `ALTERA_UART_DIVISOR_REG` using `uartclk / baud`.
- Runtime signal: IRQ and no-IRQ polling modes should both deliver RX and drain TX.
- Runtime signal: break/parity/frame/overrun counters should update from STATUS exception bits, with known residual risk around termios masks.
