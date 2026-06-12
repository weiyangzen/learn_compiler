# Research: sources/linux/drivers/tty/serial/amba-pl010.c

## Purpose

`amba-pl010.c` is the Linux serial-core driver for the ARM AMBA PL010 UART. It exposes up to eight `ttyAM` ports through a `uart_driver`, binds AMBA devices matching the PL010 peripheral ID, and implements interrupt-driven receive/transmit, modem status handling, optional console support, and suspend/resume handoff through serial core.

## Important APIs/data structures

- `struct uart_amba_port` wraps `struct uart_port` with the AMBA device pointer, clock, old modem status, and optional platform data.
- `amba_pl010_pops` is the serial-core `uart_ops` table: TX/RX control, modem control, break control, startup/shutdown, termios, line discipline, type/config/verify, and port resource callbacks.
- `amba_reg` is the `uart_driver` registered as `ttyAM`, major `204`, minor `16`, with `UART_NR`/`SERIAL_AMBA_NR` ports.
- `amba_ports[UART_NR]` stores active port instances by serial line and is also used by the console path.
- Console support is compiled by `CONFIG_SERIAL_AMBA_PL010_CONSOLE` and registers `amba_console` with `pl010_console_write()` and `pl010_console_setup()`.

## Control flow

Probe finds a free entry in `amba_ports`, allocates `uart_amba_port`, maps the AMBA resource with `devm_ioremap()`, obtains the clock, fills `uart_port`, lazily registers `amba_reg`, then calls `uart_add_one_port()`. Startup enables the clock, records `uartclk`, requests the IRQ, snapshots modem status, and enables UART/RX/timeout interrupts. The IRQ handler loops up to `AMBA_ISR_PASS_LIMIT`, servicing receive, transmit, and modem-status causes before returning through serial-core sysrq handling.

Receive drains `UART01x_DR` while `UART_RX_DATA()` is true, translates PL010 error bits into TTY flags, updates `icount`, handles sysrq, and pushes characters to the flip buffer. Transmit writes `x_char` first and then consumes the xmit FIFO while `UART_TX_READY()` holds; TX interrupt enable is toggled by `pl010_start_tx()` and `pl010_stop_tx()`. Termios calculates the divisor, line-control word, status masks, modem-status interrupt enable, and writes divisor registers before `UART010_LCRH`, which the code comments mark as ordering-sensitive.

Shutdown frees the IRQ, disables the control register, clears break/FIFO state, and disables the clock. Remove unregisters the serial port, clears `amba_ports`, and unregisters the driver when no PL010 ports remain. PM suspend/resume delegates to `uart_suspend_port()` and `uart_resume_port()`.

## Dependencies

The driver depends on AMBA bus probing (`linux/amba/bus.h`), AMBA serial register definitions (`linux/amba/serial.h`), common serial core and TTY flip-buffer APIs, clock APIs, I/O accessors, sysrq, console infrastructure, and optional PM sleep support.

## Integration points

It integrates with the AMBA driver model via `pl010_driver` and `pl010_ids`, serial core via `uart_driver`/`uart_ops`, Linux console via `amba_console`, device PM through `SIMPLE_DEV_PM_OPS`, and platform data hooks carried in `dev_get_platdata()`. User-visible devices are `ttyAM*`.

## Risks

- Register programming order matters for divisor and line-control updates; changing it can corrupt baud setup.
- `amba_ports` is global shared state; probe/remove paths must preserve line assignment and lazy driver registration semantics.
- Interrupt loops rely on `AMBA_ISR_PASS_LIMIT` to avoid livelock under persistent interrupt status.
- Clock enable/disable balance is critical across startup failure paths and shutdown.
- The PL010 code assumes 16-byte FIFOs and PL010 register layout; mixing with PL011-style hardware would be unsafe.

## Test/build signals

Relevant build signals are `CONFIG_SERIAL_AMBA_PL010`, `CONFIG_SERIAL_AMBA_PL010_CONSOLE`, `CONFIG_PM_SLEEP`, and AMBA bus availability. Compile coverage should catch serial-core API drift, AMBA ID table shape, and console registration. Runtime signals include AMBA probe logs, `ttyAM*` creation, IRQ-driven RX/TX, console output if enabled, correct termios baud/parity/stop handling, modem-status wakeups, and suspend/resume preserving usable ports.
