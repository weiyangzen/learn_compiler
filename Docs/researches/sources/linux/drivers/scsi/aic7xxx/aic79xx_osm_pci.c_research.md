# Research: sources/linux/drivers/scsi/aic7xxx/aic79xx_osm_pci.c

## Purpose

This file is the Linux PCI attachment layer for AIC79xx controllers. It registers the PCI driver, matches supported Adaptec IDs, allocates and configures `ahd_softc` instances, maps device registers and interrupts, and handles remove and power-management callbacks.

## Important APIs/Data Structures

- `ahd_linux_pci_id_table` lists supported PCI IDs using IDs from `aic79xx_pci.h`.
- `aic79xx_pci_driver` supplies Linux PCI callbacks: probe, remove, PM suspend/resume, and ID table.
- `ahd_linux_pci_dev_probe` performs device enablement, DMA mask selection, AHD allocation, core PCI configuration, multifunction flag inheritance, and SCSI host registration.
- `ahd_pci_map_registers` chooses memory-mapped register access when allowed and working, then falls back to PIO.
- `ahd_pci_map_int` registers the shared IRQ using `ahd_linux_isr`.

## Control Flow

Driver init calls `ahd_linux_pci_init`, which registers the PCI driver. On probe, the code finds a matching core PCI identity, builds an adapter name, allocates `ahd_softc`, enables the PCI function, sets bus mastering, selects a 64-bit, 39-bit, or 32-bit DMA mask, and delegates hardware setup to `ahd_pci_config`. After successful configuration, second functions on multifunction devices inherit BIOS flags from function zero, driver data is attached to the `pci_dev`, and the Linux SCSI host is registered.

Register mapping first disables MEM/PIO command bits, tries to request and `ioremap` BAR1 for memory I/O, validates access with `ahd_pci_test_register_access`, and falls back to requesting BAR0/BAR3 PIO windows if needed. Remove unregisters the SCSI host, disables controller interrupts under lock, and frees the core object.

## Dependencies

This file depends on Linux PCI resource, DMA mask, IRQ, PM, and driver registration APIs. It includes `aic79xx_osm.h`, `aic79xx_inline.h`, and `aic79xx_pci.h`, and calls core routines such as `ahd_find_pci_device`, `ahd_pci_config`, `ahd_suspend`, `ahd_resume`, `ahd_intr_enable`, and `ahd_free`.

## Integration Points

It is invoked by module init/exit in `aic79xx_osm.c`. It calls back into OS glue for interrupt handling and host registration, while core PCI setup in `aic79xx_pci.c` calls its mapping functions. The resulting mapping fields populate `ahd->tags`, `ahd->bshs`, and `ahd->platform_data`.

## Risks

Probe has several staged allocations and enables; errors must free the partially allocated `ahd_softc` and avoid leaked resources. The memory I/O validation path adjusts the mapped pointer by BAR offset and later unmaps the adjusted pointer, which should be reviewed against Linux `iounmap` expectations. PIO BAR indexing relies on a comment about 64-bit BAR counting. Multifunction inheritance assumes function zero has already probed and stored driver data.

## Test/Build Signals

Build signals include compatibility with current `struct pci_driver`, PM macros, DMA mask helpers, and IRQ registration APIs. Runtime signals include PCI ID matching, successful MEMIO or PIO fallback, IRQ delivery, suspend/resume register restoration through core PCI callbacks, SCSI host appearance after probe, and complete resource release on remove.
