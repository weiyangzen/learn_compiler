# Research: sources/linux/drivers/tty/serial/arc_uart.c

## Purpose

`arc_uart.c` is the Synopsys ARC on-chip UART driver. It provides a small interrupt-driven serial-core implementation for `snps,arc-uart` device-tree nodes, exposes `ttyARC*` ports, and supports optional console, early console, and polling console operation.

## Important APIs/data structures

- Register offset and bit macros define the ARC UART hardware interface: data, status, baud low/high, RX/TX interrupt enable bits, FIFO-empty bits, and RX error bits.
- `struct arc_uart_port` wraps `struct uart_port` and stores the configured baud from device tree.
- `arc_uart_ports[CONFIG_SERIAL_ARC_NR_PORTS]` is the static port array.
- `arc_uart_driver` registers `ttyARC` devices with serial core.
- `arc_serial_pops` is the `uart_ops` table for TX/RX, startup/shutdown, termios, config, verify, and optional poll I/O.

## Control flow

Module init registers `arc_uart_driver` and the platform driver. Probe requires a device-tree node, uses the `serial` alias or zero as the line number, reads `clock-frequency` and `current-speed`, maps the MMIO resource, maps the IRQ, fills the static `uart_port`, and calls `uart_add_one_port()`.

Startup disables all UART interrupts, requests the IRQ, and enables only RX interrupts. The ISR demultiplexes one shared RX/TX interrupt source using status bits. RX handling drains the four-deep receive FIFO until `RXEMPTY`, clears overflow/framing errors, updates counters, passes sysrq characters, inserts data into the TTY layer, and pushes the flip buffer. TX handling disables TX interrupts first, locks the port, sends the next character if TX is not stopped, and reenables TX interrupts only when a character was sent.

Termios computes the ARC divisor with `hw_val = CLK / (BAUD * 4) - 1`, writes low/high baud registers, constrains timeout through serial core, and updates status masks for RX errors. Console write is polled and protected by the port lock. Early console setup programs the divisor from the earlycon baud and installs a polled write callback.

## Dependencies

The driver depends on platform and OF probing, OF IRQ/address helpers, serial core, TTY flip buffers, console/sysrq support, MMIO byte accessors, and configuration constants such as `CONFIG_SERIAL_ARC_NR_PORTS` and `CONFIG_SERIAL_ARC_CONSOLE`.

## Integration points

It integrates with OF compatible `"snps,arc-uart"`, serial-core device registration as `ttyARC*`, optional `OF_EARLYCON_DECLARE()` for early boot logging, optional console-poll operations, and platform-driver registration under `"arc-uart"`.

## Risks

- The hardware has minimal modem/break support; modem signals are faked as always asserted and break control is a no-op.
- TX FIFO size is treated as one for serial core even though RX has a small FIFO; throughput depends on interrupt cadence.
- Probe requires `clock-frequency` and `current-speed`; missing properties fail the device.
- `irq_of_parse_and_map()` result is assigned directly, so invalid IRQ mapping should be watched in platform testing.
- `arc_serial_stop_tx()` busy-waits for TX empty before disabling TX interrupts, which can stall if hardware status is broken.

## Test/build signals

Build signals include `CONFIG_SERIAL_ARC`, `CONFIG_SERIAL_ARC_CONSOLE`, `CONFIG_SERIAL_ARC_NR_PORTS`, OF, and optional `CONFIG_CONSOLE_POLL`. Runtime signals include successful DT probe, `ttyARC*` creation, early console output for `"snps,arc-uart"`, correct baud programming from `clock-frequency/current-speed`, RX error accounting, interrupt-driven TX wakeups, and clean unregister in module exit.
