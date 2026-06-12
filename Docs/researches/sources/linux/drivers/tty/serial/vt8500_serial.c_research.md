# Research: sources/linux/drivers/tty/serial/vt8500_serial.c

## Purpose
Implements the VIA/WonderMedia VT8500-family UART driver with device name `ttyWMT`. It supports interrupt-driven RX/TX, CTS/RTS modem control, baud/divisor programming, optional console and poll-console paths, OF matching for VT8500 and WM8880 variants, and clock-based setup.

## Important APIs/Data Structures
`struct vt8500_port` embeds `struct uart_port` and stores a printable IRQ name, clock pointer, clock predivisor, cached interrupt-enable mask, and variant flags. Global state includes `vt8500_ports_in_use` for device-tree port allocation and `vt8500_uart_ports[]` for console lookup. Key handlers include `vt8500_irq()`, `handle_rx()`, `handle_tx()`, `vt8500_set_baud_rate()`, `vt8500_set_termios()`, `vt8500_startup()`, `vt8500_shutdown()`, and `vt8500_serial_probe()`.

## Control Flow
`device_initcall()` registers the `uart_driver` and platform driver. Probe matches variant flags, gets IRQ and serial alias/free line, reserves a port bit, allocates private state, maps MMIO with devm helpers, obtains and enables the OF clock, computes the UART clock and predivisor, initializes `uart_port`, stores it in `vt8500_uart_ports[]`, and calls `uart_add_one_port()`.

Startup requests a high-triggered IRQ and enables TX/RX. The IRQ handler locks the port, reads and acknowledges `URISR`, then dispatches RX FIFO, TX FIFO, and CTS-delta handlers. RX handles overrun first, drains FIFO entries from `URFIDX`/`RXFIFO`, maps frame/parity status, handles SysRq, and pushes the tty buffer. TX uses `uart_port_tx()` to write bytes while `vt8500_tx_empty()` indicates FIFO capacity. Termios programs baud divisor, parity, character size, stop bits, variant RTS/CTS switch, FIFO reset, and interrupt enables.

## Dependencies
Depends on serial core, tty flip buffers, platform/OF device matching, common clock APIs, MMIO accessors, IRQ handling, and optional console/poll-console configuration. The register definitions and FIFO semantics are local to this file.

## Integration Points
Binds `via,vt8500-uart` and `wm,wm8880-uart`; WM8880 enables `VT8500_HAS_SWRTSCTS_SWITCH`. Registers `ttyWMT` with six possible ports and optional serial console named `ttyWMT`. Port numbering comes from `serial` aliases when present, otherwise from `vt8500_ports_in_use`.

## Risks
The platform driver defines probe only and has no remove callback in this file, so port removal, clock disable, and bitmap cleanup are not represented. Several probe failures after `test_and_set_bit()` can return without clearing the reserved port bit. `uart_add_one_port()` return value is ignored. The console write helper calls `vt8500_write()` with arguments ordered as if offset/value were reversed when disabling/restoring interrupts, which is a suspicious local bug. `vt8500_break_ctl()` sets break but does not clear it on a false `break_ctl` argument.

## Test/Build Signals
Build depends on VT8500 serial config and OF clock support. Runtime signals include successful `ttyWMT*` registration, clock enable success, correct serial alias allocation, IRQ delivery, RX error counters, CTS wakeups, baud changes over 900-921600, console output when enabled, and verification that suspend/remove scenarios are either unsupported or handled outside this file.
