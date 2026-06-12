# Research: sources/linux/include/linux/alcor_pci.h

## Purpose
This header defines register maps, constants, private state, and I/O helpers for Alcor Micro AU6601/AU6621 PCI card-reader controllers.

## Important APIs/Data Structures
It defines PCI IDs, driver names, clock and DMA limits, SD/MMC and MemoryStick register offsets, interrupt masks, transfer control bits, and card-detect bits. `struct alcor_dev_cfg` stores DMA mode configuration. `struct alcor_pci_priv` stores PCI devices, MMIO base, IRQ, ID, and config. I/O helpers read/write 8/16/32-bit and big-endian values.

## Control Flow
Drivers identify hardware by PCI ID, map registers, configure clocks/power/card mode, issue commands through command/data registers, handle interrupts, and use common read/write helpers against `iobase`.

## Dependencies
It depends on PCI, MMIO, Linux bit macros, integer types, and card-reader driver implementations.

## Integration Points
The shared PCI core for Alcor readers and child SD/MMC/MS drivers use this common register contract.

## Risks
Several registers are reverse engineered or variant-specific. AU6601 and AU6621 DMA behavior differs, especially address-triggered DMA. Wrong interrupt masks or endian helpers can lose completions.

## Test/Build Signals
Signals include PCI probe, card insertion/removal interrupts, SD/MMC and MemoryStick transfers, DMA/PIO paths, and controller reset behavior.
