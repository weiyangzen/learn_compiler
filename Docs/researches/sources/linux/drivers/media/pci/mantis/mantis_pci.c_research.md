# Research: sources/linux/drivers/media/pci/mantis/mantis_pci.c

## Purpose
`mantis_pci.c` performs low-level PCI resource setup and teardown for Mantis devices: enablement, DMA mask, BAR mapping, IRQ registration, and driver data installation.

## Important APIs/Data Structures
Exports are `mantis_pci_init` and `mantis_pci_exit`. It uses `struct pci_dev`, `struct mantis_pci`, `struct mantis_hwconfig`, BAR0 MMIO state, and the board-provided `irq_handler` callback.

## Control Flow
Init enables the PCI device, requests a 32-bit coherent DMA mask, sets bus mastering, requests BAR0 memory, ioremaps it, records latency/revision, requests a shared IRQ with the configured handler, and stores driver data. Failure paths unwind mapping, memory region, and PCI enable state. Exit frees IRQ, unmaps MMIO, releases BAR0, and disables the device.

## Dependencies
It depends on Linux PCI, MMIO, IRQ, and DMA mask APIs plus `mantis_common.h` and `mantis_reg.h`.

## Integration Points
`mantis_cards.c` calls this first during probe and last during teardown. All later subsystems depend on `mantis->mmio` and the IRQ installed here.

## Risks
`mantis->mantis_addr` is printed but not assigned in this file. Shared IRQ handling depends on the top-level handler correctly returning `IRQ_NONE` for unrelated interrupts.

## Test/Build Signals
Runtime signals include successful BAR0 request/remap, IRQ registration, and correct cleanup on probe failure or module removal.
