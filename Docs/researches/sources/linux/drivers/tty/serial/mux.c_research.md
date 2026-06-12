# Research: sources/linux/drivers/tty/serial/mux.c

## Purpose
This file implements the PA-RISC serial MUX driver for HP server MUX console hardware. It exposes MUX lines as `ttyB` devices, supports console output on line 0, and uses a periodic timer rather than hardware IRQs to poll RX and TX state.

## Important APIs and Data Structures
- `struct mux_port` embeds a `struct uart_port` and an `enabled` flag used by the polling timer.
- `mux_ports[MUX_NR]` stores up to 256 static MUX ports; `port_cnt` tracks how many were discovered.
- `mux_driver` registers the `ttyB` UART driver on `MUX_MAJOR`.
- `mux_timer` drives periodic polling every `MUX_POLL_DELAY`.
- `UART_PUT_CHAR()` and `UART_GET_FIFO_CNT()` access the MUX data and FIFO-count registers.
- `mux_pops` is the serial-core operations table, mostly no-op for modem control and termios because the hardware is minimal.

## Control Flow
Initialization registers two PA-RISC drivers so built-in MUX devices are probed before add-in MUX cards. Probe determines port count from IODC data, with a K-class special case that limits the built-in MUX to one connected port. The first successful probe registers the UART driver, maps each port's MMIO window, initializes the `uart_port`, and calls `uart_add_one_port`.

Open/startup marks the port enabled. The global timer iterates enabled ports, reading available RX data and writing pending TX data, then reschedules itself. RX reads the data register until EOFIFO, skips status words, handles break/sysrq, inserts normal TTY characters, and pushes only if new bytes arrived. TX writes from the serial-core xmit FIFO up to available FIFO capacity and then waits for FIFO drain through `mux_tx_done()`. Shutdown clears the enabled flag.

## Dependencies
- PA-RISC firmware and bus APIs: `pdc_iodc_read`, `struct parisc_device`, `register_parisc_driver`, and PA-RISC device ID tables.
- Linux serial core, TTY flip buffers, console, sysrq, timers, delays, MMIO, and resource reservation.
- Console code is guarded by `CONFIG_SERIAL_MUX_CONSOLE`.

## Integration Points
- Device matching uses PA-RISC hardware IDs for built-in and generic MUX devices.
- Console registration is line 0 only and uses `ttyB`.
- `mux_init()` starts polling only if at least one port was discovered during driver registration.
- Serial core sees `PORT_MUX`; modem control lines are reported as always active where needed.

## Risks
- No hardware interrupts are used; latency and throughput depend on the fixed 30 ms polling interval.
- `mux_tx_done()` busy-waits with `udelay(1)` until FIFO count reaches zero.
- Probe uses `BUG_ON()` for failed `uart_add_one_port()` and for unexpected remove accounting, which can panic instead of gracefully failing.
- Resource request return values are not checked in probe.
- The file comment says the driver currently only supports the console on port 0 fully; non-console MUX functionality is basic.

## Test and Build Signals
- Build coverage requires PA-RISC architecture support and the serial MUX driver option.
- Runtime success signals include `Serial mux driver (N ports) Revision: 0.6`, `ttyB` devices, active timer polling, and console output on `ttyB0` when configured.
- Failure signals include invalid IODC status, failed UART driver registration, missing MMIO mapping, no discovered ports, or timer not starting because `port_cnt` remains zero.
