# Research: sources/linux/drivers/mcb/mcb-pci.c

## Purpose
This file implements the PCI carrier driver for MEN Chameleon Bus devices. It binds known MEN/Altera PCI IDs, maps BAR0 as the Chameleon descriptor table, creates an MCB bus, and attaches parsed MCB child devices.

## Important APIs/Data Structures
`struct priv` stores the carrier bus, physical map base, and mapped descriptor base. `mcb_pci_tbl` matches `PCI_VENDOR_ID_MEN` and `PCI_VENDOR_ID_ALTERA` with the MEN Chameleon device ID. `mcb_pci_get_irq()` maps each MCB child IRQ to the parent PCI IRQ.

## Control Flow
Probe allocates private state, enables the PCI device, rejects IO-mapped BAR0, requests/maps `CHAM_HEADER_SIZE`, allocates an MCB bus, installs the IRQ callback, and calls `chameleon_parse_cells()`. If the parser returns a smaller table size, the driver remaps the exact table length. It then calls `mcb_bus_add_devices()` to attach child drivers. Remove releases the bus and disables the PCI device.

## Dependencies
The file depends on PCI core APIs, MMIO resource management, MCB exported APIs, and private Chameleon constants from `mcb-internal.h`.

## Integration Points
It imports the `MCB` namespace and acts as a bridge from PCI enumeration to MCB child enumeration. Parsed child drivers see the PCI device as their DMA parent through the MCB core setup.

## Risks
Only memory-mapped BAR0 is supported. All child IRQs collapse to `pdev->irq`, so per-function IRQ distinctions are not represented. If remapping to actual table size fails after a successful parse, the already allocated MCB bus is released.

## Test/Build Signals
Build requires `CONFIG_MCB_PCI` and `PCI`. Runtime signals include PCI ID match, successful BAR0 request/map, positive Chameleon parse result, optional remap to table size, and child devices appearing on `/sys/bus/mcb`.
