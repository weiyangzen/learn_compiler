# Research: sources/linux/drivers/input/touchscreen/htcpen.c

## Purpose
`htcpen.c` is an ISA/I/O-port touchscreen driver for the HTC Shift. It talks to the embedded controller through fixed I/O ports and reports single-touch pen coordinates.

## Important APIs/Data Structures
The driver has module parameters `invert_x` and `invert_y`. Core functions are `htcpen_interrupt()`, `htcpen_open()`, `htcpen_close()`, `htcpen_isa_probe()`, and `htcpen_isa_remove()`. It registers an `isa_driver` only on matching DMI systems.

## Control Flow
Module init checks DMI vendor/product and registers one ISA instance. Probe reserves three I/O-port regions, allocates input, requests IRQ 3, clears pending interrupt state, and registers input. Input open writes the enable command; close writes disable and synchronizes IRQ. The IRQ reads touch state, X/Y high bytes and shared low bits through indexed EC ports, computes 2040-scale coordinates, optionally inverts axes, suppresses edge values, reports touch and coordinates, syncs input, and clears the IRQ latch.

## Dependencies
It depends on ISA driver support, DMI matching, x86-style I/O port access, IRQ handling, input core, and module parameters.

## Integration Points
The DMI table matches HTC Shift systems. The input device is `HTC Shift EC TouchScreen` on BUS_ISA. Suspend/resume hooks disable/enable the EC command when power management is compiled in.

## Risks
The driver uses hard-coded ports and IRQ 3, so accidental binding on the wrong system would be unsafe; DMI gating mitigates this. There is no device tree or ACPI discovery. Coordinate filtering drops X values of exactly 0 or max, which may hide real edge contacts.

## Test/Build Signals
`module_init()`/`module_exit()`, DMI device table, and `isa_register_driver()` are the registration signals. Runtime diagnostics include I/O region and IRQ allocation failures.
