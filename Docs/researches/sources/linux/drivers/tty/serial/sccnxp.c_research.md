# Research: sources/linux/drivers/tty/serial/sccnxp.c

## Purpose
`sccnxp.c` is a platform UART driver for NXP/Philips SCC/SCN/SCx serial chips such as SC2681, SC269x, SC289x, SC28202, and SC686xx. It registers a per-device `uart_driver`, maps MMIO registers, handles interrupt or timer polling, supports optional console output, and adapts multiple chip variants through a chip capability table.

## Important APIs/Data Structures
- `struct sccnxp_chip` describes variant name, UART count, clock limits, feature flags, FIFO size, and register cycle delay.
- `struct sccnxp_port` owns the `uart_driver`, up to two `uart_port`s, opened flags, IRQ mask shadow, selected chip descriptor, spinlock, optional polling timer, platform data, regulator, and optional console.
- Chip descriptors encode `SCCNXP_HAVE_IO` and `SCCNXP_HAVE_MR0` capabilities.
- `sccnxp_ops` implements UART operations including startup/shutdown, TX/RX, modem control, termios, break, type, resource hooks, and verification.
- Platform ID table maps device names to chip descriptors.

## Control Flow
- Probe maps MMIO, allocates `sccnxp_port`, enables optional regulator and clock, validates clock frequency, copies platform data, chooses IRQ or polling, registers a UART driver, initializes each `uart_port`, adds ports, disables chip interrupts, then requests threaded IRQ or starts a polling timer.
- Register helpers apply per-chip `trwd` delay and per-port register offset `(line << 3) + reg`.
- RX handler drains `RHR` while `SR_RXRDY` is set, maps status bits to tty flags, handles break/sysrq, updates counters, and pushes tty flip data.
- TX handler sends xchar or FIFO data while `SR_TXRDY`, disables TX interrupt once the FIFO is empty, and toggles direction output on chips with I/O.
- IRQ/timer path calls `sccnxp_handle_events()`, reads ISR masked by IMR shadow, and dispatches per-open-port RX/TX handlers.
- Remove frees IRQ/timer, removes UART ports, unregisters the UART driver, and disables the regulator.

## Dependencies
- Uses platform bus, MMIO accessors, serial core, tty flip buffer, timer, IRQ, clock, regulator, platform data from `linux/platform_data/sccnxp.h`, and optional console support.
- Relies on serial core exports for UART driver registration, port addition/removal, termios parsing, timeout updates, console helpers, and RX/TX accounting.

## Integration Points
- Platform device IDs select chip behavior; no OF table is present in this file.
- Optional platform data controls register shift, poll interval, and modem-control input/output mapping.
- Console support is gated by `CONFIG_SERIAL_SCCNXP_CONSOLE` and uses `uart_console_write()`/`uart_set_options()`.
- Poll mode is selected by nonzero `pdata.poll_time_us`; otherwise an IRQ resource is mandatory.

## Risks
- Probe registers a separate `uart_driver` per platform device; major/minor constants and `ttySC` naming must not conflict unexpectedly with other drivers.
- Error unwinding after partially added ports is sparse around `uart_add_one_port()` return values.
- Modem-control mappings are platform-data bitfields; invalid mappings can read or drive wrong I/O pins.
- Poll mode repeatedly locks and scans registers at platform-provided intervals, so bad poll timing can increase latency or CPU load.
- The driver uses byte MMIO and register shifts; incorrect `reg_shift` breaks all register access.

## Test/Build Signals
- Build coverage should include `CONFIG_SERIAL_SCCNXP` and optionally `CONFIG_SERIAL_SCCNXP_CONSOLE`.
- Runtime signals include regulator/clock enable, successful `uart_register_driver()`, `uart_add_one_port()` for each chip channel, IRQ or timer event handling, RX/TX loopback, modem-control GPIO-style I/O, and console write if enabled.
