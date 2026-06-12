# Research: sources/linux/drivers/tty/serial/8250/8250_parisc.c

## Purpose

`8250_parisc.c` registers PA-RISC Lasi/Asp/Wax/Dino/Timi serial devices with the common 8250 core. It uses PA-RISC firmware device discovery and includes a two-driver ordering hack so legacy serial numbering matches expected physical ports.

## Important APIs and Data Structures

The central function is `serial_init_chip(struct parisc_device *dev)`, which maps the UART, fills a `uart_8250_port`, and registers it.

Two `parisc_device_id` tables are used: `lasi_tbl` for a first pass over specific Lasi devices and `serial_tbl` for the broader serial device set. Corresponding `parisc_driver` instances are registered by `probe_serial_gsc()`.

## Control Flow

During module init, `probe_serial_gsc()` registers the Lasi-specific driver first, then the general serial driver. This ordering ensures `ttyS0` maps to `SERIAL_0` on machines where Dino appears before Lasi in the device tree.

When a device probes, `serial_init_chip()` optionally obtains an IOSAPIC serial IRQ for Dino on 64-bit IOSAPIC builds, ignores unattached native-bus serial ports without IRQ, warns when a likely parent driver is missing, computes the UART address with a `0x800` offset for most versions, maps 16 bytes, fills MMIO 8250 fields, chooses a clock of `7272727` or `1843200` depending on device version, and registers the port. On registration failure, it unmaps the region.

## Dependencies

The file depends on PA-RISC device APIs, PA-RISC hardware IDs, IOSAPIC serial IRQ helper when configured, MMIO mapping, and the 8250 core.

## Integration Points

It integrates with the PA-RISC bus through `register_parisc_driver()` and with the 8250 core through `serial8250_register_8250_port()`.

## Risks

There is no remove path and successful mappings are not tracked for later unmap in this file, matching early platform initialization style. IRQ absence is treated as `-ENODEV`, with special informational logging depending on parent hardware type.

The address offset and clock-rate selection are keyed by `sversion`; incorrect firmware IDs would map the wrong address or baud clock.

## Test and Build Signals

Build signals include PA-RISC-specific headers and `MODULE_DEVICE_TABLE(parisc, ...)`. Runtime validation is successful registration in the intended order, correct IRQ detection on Dino/IOSAPIC systems, valid baud rates for Lasi versus Dino-like clocks, and warning behavior for unconfigured parent devices.
