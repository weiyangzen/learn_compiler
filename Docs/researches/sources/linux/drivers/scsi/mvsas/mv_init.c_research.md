# Research: sources/linux/drivers/scsi/mvsas/mv_init.c

## Purpose
Implements PCI/module initialization, libsas host setup, resource allocation, interrupt routing, sysfs attributes, and cleanup for the Marvell mvsas driver.

## Important APIs/Data Structures
Key objects include global `interrupt_coalescing`, `mvs_stt`, chip table `mvs_chips`, `mvs_sht`, `mvs_transport_ops`, PCI ID table `mvs_pci_table`, and `mvs_pci_driver`. Main functions include `mvs_init`, `mvs_exit`, `mvs_pci_init`, `mvs_pci_remove`, `mvs_pci_alloc`, `mvs_alloc`, `mvs_free`, `mvs_interrupt`, optional `mvs_tasklet`, `mvs_prep_sas_ha_init`, `mvs_post_sas_ha_init`, `mvs_ioremap`, and interrupt coalescing sysfs show/store handlers.

## Control Flow
Module init attaches a libsas transport and registers the PCI driver. PCI probe enables the device, requests BARs, sets DMA masks, allocates a SCSI host and SAS HA, prepares libsas arrays, creates one `mvs_info` per chip core through chip-specific ioremap/allocation, initializes SAS addresses, calls the chip dispatch `chip_init`, registers the SCSI host and SAS HA, requests the shared IRQ, enables chip interrupts, and scans. Interrupts read chip status on core 0, then either schedule a tasklet or directly dispatch to each core's chip-specific ISR. Remove unregisters libsas/SCSI state, disables interrupts, frees IRQs, releases each core, and tears down PCI resources.

## Dependencies
Depends on `mv_sas.h`, libsas transport APIs, SCSI host APIs, PCI APIs, DMA pools/coherent allocation, bitmap allocation, optional tasklets, and chip dispatch tables from `mv_64xx.c` and `mv_94xx.c`.

## Integration Points
This is the entry point connecting Kconfig/PCI IDs to the rest of mvsas. `mvs_transport_ops` exposes low-level libsas callbacks for device discovery, command execution, PHY control, task management, and GPIO writes. Sysfs host attributes expose driver version and interrupt coalescing control.

## Risks
Probe error paths share labels and may not unwind every allocation made before a later failure. Multi-core chips rely on `mvs_prv_info` arrays and common IRQ status from core 0. DMA pool/coherent allocation sizes must match chip capabilities. The global `interrupt_coalescing` setting is applied to all cores and accepts values below `0x10000` only.

## Test/Build Signals
Build with `SCSI_MVSAS` as module/built-in, with and without tasklet mode. Runtime validation should cover PCI IDs for both dispatch families, 32-bit and 64-bit DMA mask fallback, SCSI host and SAS HA registration, IRQ handling across multi-core chips, sysfs `interrupt_coalescing` reads/writes, and clean remove/unload.
