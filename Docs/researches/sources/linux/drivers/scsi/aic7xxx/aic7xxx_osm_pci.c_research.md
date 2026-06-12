# Research: sources/linux/drivers/scsi/aic7xxx/aic7xxx_osm_pci.c

## Purpose

This file is the Linux PCI attachment glue for AIC7xxx PCI controllers. It binds Linux's `pci_driver` model to the portable PCI configuration code in `aic7xxx_pci.c`, provides the Linux PCI ID table, manages probe/remove/power callbacks, maps device registers, requests interrupts, and wraps PCI config-space reads and writes.

## Important APIs/Data Structures

`ahc_linux_pci_id_table` is the module device table used by Linux PCI matching. It references ID macros from `aic7xxx_pci.h` and uses broad masks for generic chip probes. `aic7xxx_pci_driver` registers the driver name, probe callback, remove callback, PM operations, and ID table.

Important functions are `ahc_linux_pci_dev_probe()`, `ahc_linux_pci_dev_remove()`, `ahc_linux_pci_dev_suspend()`, `ahc_linux_pci_dev_resume()`, `ahc_pci_read_config()`, `ahc_pci_write_config()`, `ahc_pci_map_registers()`, and `ahc_pci_map_int()`.

## Control Flow

Probe starts when Linux matches a PCI device. `ahc_linux_pci_dev_probe()` asks `ahc_find_pci_device()` for a matching identity, allocates an adapter name and `ahc_softc`, enables the PCI device, sets bus mastering, chooses a DMA mask, stores the PCI device pointers, and calls `ahc_pci_config()` for hardware setup. For second functions on multifunction devices, it inherits BIOS and primary-channel flags from function 0. Finally it stores driver data and registers the SCSI host through `ahc_linux_register_host()`.

Removal obtains `ahc_softc` from `pci_get_drvdata()`, removes the SCSI host if present, disables interrupts under the adapter lock, and frees the core adapter object. Suspend delegates to `ahc_suspend()`. Resume restores PCI-specific state with `ahc_pci_resume()` and then calls `ahc_resume()`.

Register mapping prefers memory-mapped I/O. `ahc_pci_map_registers()` reserves BAR1, maps it with `ioremap()`, enables memory access, and validates access with `ahc_pci_test_register_access()`. If memory mapping is unavailable or fails validation, it falls back to PIO through BAR0. Interrupt mapping uses `request_irq()` with `IRQF_SHARED` and stores the IRQ in platform data on success.

## Dependencies

This file depends on `aic7xxx_osm.h` for Linux platform types and `aic7xxx_pci.h` for ID constants. It calls core PCI functions implemented in `aic7xxx_pci.c`, core allocation/free routines, Linux PCI resource APIs, Linux DMA mask APIs, and SCSI host registration from `aic7xxx_osm.c`.

## Integration Points

The file is invoked from `ahc_linux_init()` through `ahc_linux_pci_init()` and detached through `ahc_linux_pci_exit()`. It passes successful devices into `ahc_pci_config()` and later into `ahc_linux_register_host()`. It also exports the PCI config accessors used by `aic7xxx_pci.c`, making the core PCI code independent of direct Linux PCI API calls.

## Risks

The allocation error path after `kstrdup()` and `ahc_alloc()` must preserve ownership of the name and softc. DMA mask selection depends on both host architecture and chip capability; wrong 39-bit addressing setup would corrupt DMA. Resource mapping has to unwind memory mappings and regions before falling back to PIO. `ahc_linux_pci_reserve_io_region()` checks `aic7xxx_allow_memio`, despite its name suggesting memory I/O policy, so behavior should be verified before changing option semantics.

## Test/Build Signals

Build signals include `MODULE_DEVICE_TABLE(pci, ...)` generation and successful compilation with `CONFIG_PCI`. Runtime signals include PCI modalias autoloading, probe logs for supported IDs, successful memory-mapped or PIO register tests, shared IRQ registration, SCSI host scan after probe, clean removal through `scsi_remove_host()`, and suspend/resume retaining adapter state.
