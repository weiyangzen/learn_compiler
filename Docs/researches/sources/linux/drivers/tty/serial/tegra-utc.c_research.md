# Research: sources/linux/drivers/tty/serial/tegra-utc.c

## Purpose
This file implements the NVIDIA Tegra UART Trace Controller (UTC) serial driver. It exposes UTC clients as `ttyUTC` UART ports with separate TX and RX MMIO regions, interrupt-driven RX/TX FIFOs, optional early console, NBCON console support, console polling, and devicetree-configured thresholds.

## Important APIs and Data Structures
`struct tegra_utc_port` embeds `struct uart_port`, optional `console`, RX/TX base addresses, interrupt masks, FIFO size, and RX/TX thresholds. Register and bit definitions cover enable, command, data, FIFO status/occupancy, and interrupt registers. `tegra_utc_uart_ops` defines serial-core callbacks, while `tegra_utc_driver` and `tegra_utc_platform_driver` register up to `TEGRA_UTC_UART_NR` ports.

## Control Flow
Probe reads `tx-threshold` and `rx-threshold`, obtains SoC FIFO size from match data, maps named `tx` and `rx` resources, reads generic UART port properties, stores driver data, and adds/registers the port and optional console. Startup initializes TX and RX hardware, clears and masks interrupts, enables clients, and requests the dedicated IRQ. The ISR loops over pending RX and TX interrupt status: RX clears interrupts and drains up to 256 FIFO characters into the tty buffer with sysrq handling; TX clears request interrupts and writes queued bytes while the FIFO is not full. Termios forces 8-N-1 without hardware flow control.

## Dependencies
The file depends on serial core, tty flip buffers, MMIO accessors, platform resources by name, device properties, devicetree match data, IRQ handling, polling helpers, console and NBCON APIs, and optional earlycon support.

## Integration Points
The driver binds `nvidia,tegra264-utc`, uses named MMIO resources `tx` and `rx`, consumes required `tx-threshold` and `rx-threshold` properties, exposes `ttyUTC`, and declares earlycon support for the same compatible. Console support uses atomic/threaded NBCON callbacks and port-property-driven line numbering.

## Risks
The driver assumes separate TX and RX register regions and required threshold properties; missing properties abort probe. `tegra_utc_setup_port()` logs a setup failure but probe continues to registration, so a nonzero setup result can still lead to later registration behavior that deserves scrutiny. RX status overflow is counted but data is still inserted as normal. Console writers rely on FIFO occupancy and may busy-poll for space. The port type is set to `PORT_TEGRA_TCU`, which may be intentional reuse but is a naming mismatch for UTC.

## Test and Build Signals
Build signals include `CONFIG_SERIAL_TEGRA_UTC`, optional console, earlycon, and console-poll paths. Runtime signals include `ttyUTC*` registration with devicetree line properties, valid TX/RX resource mapping, IRQ-driven RX/TX, forced 8-N-1 termios, working early console and NBCON console output, FIFO threshold behavior, overflow counters, and clean UART driver unregister on module exit.
