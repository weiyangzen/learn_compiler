# Research: sources/linux/drivers/media/pci/mantis/mantis_cards.c

## Purpose
`mantis_cards.c` is the top-level PCI driver entry for the Mantis bridge family. It binds supported subsystem IDs to board-specific `mantis_hwconfig` records, sequences device bring-up, and owns shared interrupt dispatch.

## Important APIs/Data Structures
Key entry points are `mantis_pci_probe`, `mantis_pci_remove`, and `mantis_irq_handler`. The PCI ID table is built with `MAKE_ENTRY`, carrying a `mantis_pci_drvdata` with hardware config and optional RC map. The global `verbose` module parameter feeds `mantis->verbose` for driver logging.

## Control Flow
Probe allocates `struct mantis_pci`, installs the board IRQ handler into the config, then initializes PCI, stream routing, I2C, EEPROM MAC read, DMA, DVB, RC input, and UART in order. Removal unwinds those subsystems in reverse. The IRQ handler reads `MANTIS_INT_STAT/MASK`, acknowledges GPIF status, schedules HIF/UART work, queues DMA bottom-half work on `RISCI`, and wakes I2C waiters.

## Dependencies
It depends on Linux PCI/IRQ, DVB demux/frontend/net, RC maps, and the local Mantis PCI, DMA, DVB, I2C, IOC, UART, CA, input, register, and board-config headers.

## Integration Points
This file connects board configs such as `vp1041_config` and `vp2040_config` to the Linux PCI core and routes hardware interrupts into DMA, CA/HIF, UART, and I2C subsystems.

## Risks
IRQ handling assumes `mantis->mantis_ca` is valid for IRQ0 paths; bad init ordering or partial failures could expose null state. The probe path mutates the shared `mantis_hwconfig` by assigning `irq_handler`, so configs are effectively global mutable data.

## Test/Build Signals
Build requires the Mantis media driver objects and referenced board configs. Runtime smoke signals are successful PCI probe logs, IRQ registration, DVB adapter creation, RC input registration, and clean removal without leaked IRQ/workqueue activity.
