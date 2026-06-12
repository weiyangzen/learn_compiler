# Research: sources/linux/drivers/gpio/gpio-ts5500.c

## Purpose
This driver exposes Technologic Systems TS-5500/TS-5600 digital I/O pin blocks, including DIO1, DIO2, and LCD-port-as-DIO variants, through legacy x86 I/O ports.

## Important APIs/Data Structures
`struct ts5500_dio` describes each line's value port, value mask, optional direction control port/mask, input/output capability, and hardware IRQ. `struct ts5500_priv` stores the selected pinout table, gpiochip, spinlock, optional strap state, and hardware IRQ. Pinout arrays encode board-specific block layouts.

## Control Flow
Probe selects a pinout table from the platform device ID, requests the relevant I/O port regions, handles shared port `0x7d` with a file-global reservation flag, configures LCD mode when needed, registers the gpiochip, and enables the block IRQ. GPIO input/output operations validate line capabilities and manipulate I/O port masks under a spinlock. `to_irq()` returns the direct IRQ for the one interrupt-capable line, or a strapped IRQ if enabled.

## Dependencies
It depends on platform device IDs, legacy `inb`/`outb` port I/O, devm region requests, spinlocks, and gpiolib.

## Integration Points
Platform IDs include `ts5500-dio1`, `ts5500-dio2`, `ts5500-dio-lcd`, and `ts5600-dio-lcd`. The driver integrates directly with board port maps rather than Device Tree.

## Risks
The global `hex7d_reserved` flag is not released on remove, so rebinding combinations may behave differently. IRQ support is direct hardware IRQ numbering, not an irqdomain. Capability tables must be exact because they drive both direction validation and IRQ mapping.

## Test/Build Signals
Build requires x86-style port I/O availability. Runtime validation should cover each platform ID, shared `0x7d` reservation, input-only/output-only errors, LCD DIO mode clearing, and IRQ enable/disable for IRQs 1, 6, and 7.
