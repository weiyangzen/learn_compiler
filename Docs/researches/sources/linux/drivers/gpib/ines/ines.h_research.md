# Research: sources/linux/drivers/gpib/ines/ines.h

## Purpose
This header defines private state, inline I/O helpers, INES-specific registers, FIFO/event bits, PCI bridge types, and timing/auxiliary constants for INES iGPIB 72010 boards.

## Important APIs/data structures
`enum ines_pci_chip` identifies no bridge, PLX9050, AMCC5920, Quancom, and QuickLogic5030 variants. `struct ines_priv` embeds `struct nec7210_priv` and stores PCI device, bridge I/O bases, IRQ, bridge type, and `extend_mode_bits`. `ines_inb()` and `ines_outb()` compute register addresses from the NEC7210 base and offset. Register enums define FIFO status, extended interrupt registers, FIFO counts/watermarks, transfer counter, bus control monitor, and extend mode/status. Bit enums cover ISR3/ISR4 events, FIFO enable bits, DMA control, bus line monitor bits, INES auxiliary commands, and T1 timing options.

## Control flow
This header contains only inline I/O wrappers. `ines_gpib.c` uses the constants to configure accelerated FIFO reads/writes, transfer counters, interrupt masks, bus line status, and T1 delay.

## Dependencies
It includes `nec7210.h`, `gpibP.h`, `plx9050.h`, `amcc5920.h`, `quancom_pci.h`, and Linux interrupt declarations.

## Integration points
INES board attach code fills `struct ines_priv`, selects the PCI bridge type, configures the embedded NEC7210 controller, and uses the INES registers for acceleration and interrupt wakeups.

## Risks
The inline I/O wrappers require valid `nec7210_priv.iobase` and `offset`; incorrect PCI ID metadata will address the wrong ports. The header directly combines several PCI bridge headers, increasing namespace and configuration coupling.

## Test/build signals
Compilation of `ines_gpib.c` validates all constants. Runtime validation includes bus line status reads from `BUS_CONTROL_MONITOR`, FIFO transfer counters, ISR3/ISR4 wakeups, and T1 delay programming.
