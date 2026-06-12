# Research: sources/linux/drivers/media/pci/mantis/mantis_pci.h

## Purpose
`mantis_pci.h` declares the low-level PCI lifecycle functions for the Mantis core.

## Important APIs/Data Structures
It exposes `mantis_pci_init` and `mantis_pci_exit`, both taking `struct mantis_pci *` and operating on the PCI/MMIO/IRQ members embedded in that structure.

## Control Flow
The intended sequence is PCI init before stream, I2C, DMA, DVB, input, and UART setup; PCI exit after every dependent subsystem has been stopped and freed.

## Dependencies
It depends on the shared Mantis state and the Linux PCI implementation used in `mantis_pci.c`.

## Integration Points
Used directly by `mantis_cards.c` probe and remove paths.

## Risks
The header does not enforce ownership of the IRQ or MMIO mapping; callers must follow the lifecycle ordering to avoid register access after unmap.

## Test/Build Signals
Compile-time signal is linkage to `mantis_pci.c`; runtime signal is clean PCI probe/unprobe and no IRQ firing after exit.
