# Research: sources/linux/drivers/ata/pata_pdc202xx_old.c
## Purpose
This driver covers older Promise PDC2024x and PDC20262-20267 PATA controllers. It adapts those chips' shared timing registers, custom interrupt checks, and clock-switching DMA behavior to the libata BMDMA model.

## Important APIs/Data Structures
Key routines are `pdc2026x_cable_detect()`, `pdc202xx_exec_command()`, `pdc202xx_irq_check()`, `pdc202xx_configure_piomode()`, `pdc202xx_set_piomode()`, `pdc202xx_set_dmamode()`, `pdc2026x_bmdma_start()`, `pdc2026x_bmdma_stop()`, `pdc2026x_dev_config()`, and `pdc2026x_port_start()`. Two port-operation tables, `pdc2024x_port_ops` and `pdc2026x_port_ops`, capture the capability split across controller generations.

## Control Flow
Probe chooses one of three `ata_port_info` templates based on `driver_data` and hands the device to `ata_pci_bmdma_init_one()`, except for a special Promise 20265 guard that refuses to bind behind certain Intel I2O RAID bridges. Runtime DMA on 2026x-class hardware may temporarily switch clock bits, preload a Promise-specific length register for LBA48 or ATAPI DMA cases, and then restore both the clock and PIO timing on completion.

## Dependencies
The implementation depends on PCI config space, Promise-specific BMDMA side registers, and libata BMDMA/SFF callback hooks. It also relies on host-lock serialization because the DMA clock bits for both channels live in shared registers.

## Integration Points
The PCI ID table spans both the older 20246 and several later 2026x variants, with controller generation selecting the appropriate port ops. The file plugs into libata through a normal PCI BMDMA host but carries Promise-specific command issue and IRQ-check behavior inside that framework.

## Risks
PIO and DMA timing programming share overlapping hardware registers, so each setup path can partially undo the other and must be rerun carefully. ATAPI DMA is deliberately disabled on the older Promise path, and the device-level `max_sectors = 256` cap on 2026x hardware shows that some protocol limitations are enforced here to avoid state-machine breakage.

## Test/Build Signals
The most obvious runtime signals are stable DMA completion on UDMA3+ media and the lack of ATAPI DMA use on the 2026x path. Build-time integration is standard `module_pci_driver()` wiring plus the explicit Promise PCI-ID coverage and the Intel-bridge exclusion quirk.
