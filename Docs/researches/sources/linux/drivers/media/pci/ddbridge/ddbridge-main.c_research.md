# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-main.c

## Purpose
`ddbridge-main.c` is the PCI driver shell for Digital Devices DDBridge cards. It matches PCI devices, enables and maps hardware resources, configures DMA masks and interrupts, delegates full initialization to `ddbridge-core.c`, and tears the device down on removal.

## Important APIs/Data Structures
The file defines the `msi` module parameter, PCI ID table, `struct pci_driver ddb_pci_driver`, probe/remove functions, IRQ setup/exit helpers, and module init/exit functions. It uses `struct ddb` as the per-device state allocated with `vzalloc`.

## Control Flow
Module init logs the driver version, calls `ddb_init_ddbridge` to create global class/workqueue state, and registers the PCI driver. Probe enables the PCI device, sets bus mastering, selects 64-bit or 32-bit DMA, allocates `struct ddb`, records PCI IDs, looks up `ddb_info`, maps BAR0, checks register readability, records hardware and regmap IDs, disables DMA bases, initializes IRQs, then calls `ddb_init`. Remove reverses registration: destroy ddbridge device, detach ports, release I2C, disable/free IRQs and MSI, release work and DMA state, unmap registers, and disable PCI.

## Dependencies
It depends on Linux PCI/MSI/DMA APIs, DDBridge core functions, hardware lookup from `ddbridge-hw.c`, register constants, and MMIO helpers.

## Integration Points
The PCI ID table uses `DDVID` and a list of accepted Digital Devices device IDs. IRQ setup wires either two MSI vectors (`ddb_irq_handler0` for transport stream IO and `ddb_irq_handler1` for message/I2C) or one shared handler. All substantial media setup is delegated to `ddb_init`.

## Risks
The probe error paths must preserve resource ordering across PCI enablement, BAR mapping, IRQ allocation, MSI allocation, and core init. If `dma_set_mask` fails after PCI enable, the current early return path does not explicitly disable the device. MSI configuration depends on compile-time config and platform support. The PCI table is broader than `ddbridge-hw.c` board mappings, so unknown supported vendor devices can probe with default metadata.

## Test/Build Signals
Build requires PCI and optional MSI support. Runtime signals are probe logs for detected board, hardware/regmap IDs, interrupt mode, and successful `pci_register_driver`. Removal should leave no IRQ, adapter, I2C, or sysfs resources behind.
