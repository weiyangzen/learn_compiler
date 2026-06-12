# Research: sources/linux/drivers/input/serio/pcips2.c

## Purpose
`pcips2.c` implements a PCI PS/2 keyboard/mouse interface driver, apparently for Mobility Electronics docking-station devices. It exposes each matching PCI function as one `SERIO_8042` port.

## Important APIs/data structures
`struct pcips2_data` stores the serio port, I/O base, and PCI device. Register and bit definitions describe control, status, data, TX/RX, parity, and enable bits. The PCI ID table matches vendor `0x14f2` devices `0x0123` and `0x0124` with keyboard/mouse input classes.

## Control flow
Probe enables the PCI device, requests regions, allocates state and serio, initializes the port, stores driver data, and registers the serio port. Open enables the controller, flushes stale input, requests the shared PCI IRQ, and enables RX IRQs. The interrupt handler drains all available RX bytes, computes parity flags, and forwards data via `serio_interrupt()`. Close disables the controller and frees the IRQ.

## Dependencies
The driver depends on PCI core APIs, I/O port access, IRQ handling, bit operations, delays, and the serio core.

## Integration points
Upper PS/2 protocol drivers bind to the serio port. PCI hotplug/remove unregisters the port, releases regions, and disables the PCI device.

## Risks
`pcips2_write()` busy-waits indefinitely until TX empty, with no timeout. Parity flag logic is hardware-specific and toggles based on byte hweight. The file does not distinguish keyboard versus mouse behavior except through PCI class/device matching.

## Test/build signals
Build with PCI and serio support. Runtime success means matching PCI devices probe, regions are claimed, `serio_register_port()` runs, open requests IRQ successfully, and interrupts return `IRQ_HANDLED` when RX data is available.
