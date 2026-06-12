# Research: sources/linux/drivers/tty/serial/dz.c

## Purpose
This file implements the serial-core driver for DECstation DZ11-compatible serial hardware. One DZ chip multiplexes four serial lines, exposed as `ttyS` ports, with shared MMIO, shared interrupt handling, DECstation platform address selection, and optional console support.

## Important APIs and Data Structures
`struct dz_mux` owns four `struct dz_port` entries plus atomic guards for shared MMIO mapping and IRQ ownership. `struct dz_port` embeds `struct uart_port`, records the mux pointer, and caches line parameter register state in `cflag`. `dz_ops` provides serial-core operations. Low-level access is through `dz_in()` and `dz_out()`, using offsets and bit definitions from `dz.h`.

## Control Flow
`dz_init_ports()` initializes all four ports with DECstation MMIO base, shared IRQ, line number, serial-core flags, and operations. `dz_config_port()` requests/maps the shared MMIO region and resets the mux once. Startup uses an atomic guard so the shared IRQ is requested only for the first opened line, then enables receive and transmit interrupts in `DZ_CSR`. The interrupt handler checks RX ready and TX ready bits, drains all valid receive entries from `DZ_RBUF` across line numbers, and transmits one character for the line selected in `DZ_CSR`. Shutdown disables a line’s TX and frees the shared IRQ when the last line closes.

## Dependencies
The driver depends on MIPS DECstation platform headers, `mips_machtype`, `dec_kn_slot_base`, `dec_interrupt`, `IOASIC`, serial core, TTY flip buffers, sysrq, memory-region and ioremap APIs, and `dz.h` register definitions.

## Integration Points
The module registers `serial_dz` with `ttyS` major/minor 64 and four ports. It does not use a platform driver; instead module init directly initializes ports and calls `uart_add_one_port()` for each line when `IOASIC` is absent. Console setup maps the port early, resets the chip, enables TX for PROM coexistence, and uses a polled transmitter routine that temporarily masks TX interrupts.

## Risks
Shared hardware state is protected with atomic guards, but all four ports still share a single interrupt and register window. Modem status handling is incomplete and marked with FIXME comments; it mainly handles the modem line. Break detection is synthesized from a null character with framing error. Baud support is limited to the DZ hardware table up to 9600. The driver is tightly bound to DECstation machine types and should not be generalized without replacing those platform assumptions.

## Test and Build Signals
Build signals include DECstation/MIPS serial DZ configuration and optional `CONFIG_SERIAL_DZ_CONSOLE`. Runtime signals include non-IOASIC machine detection, successful shared MMIO reservation and mapping, one IRQ registration for active lines, RX/TX through all four line numbers, baud fallback behavior, console output from `dz_console_putchar()`, and absence of resource leaks as ports are opened and closed.
