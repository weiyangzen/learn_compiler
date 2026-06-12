# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_init.c

## Purpose
This file implements the PCI driver and kernel module lifecycle for aic94xx. It handles device matching, SCSI host allocation, PCI resource mapping, DMA mask setup, hardware initialization, IRQ/MSI setup, libsas registration, sysfs attributes, BIOS flash update/verify plumbing, scan start/finish, removal, and global cache/transport setup.

## Important APIs/data structures
Public module entry/exit functions are `aic94xx_init()` and `aic94xx_exit()` through `module_init`/`module_exit`. PCI callbacks are `asd_pci_probe()` and `asd_pci_remove()` in `aic94xx_pci_driver`. Important static structures include `aic94xx_sht`, `aic94xx_transport_functions`, `aic94xx_pci_table`, `asd_pcidev_data[]`, `flash_command_table[]`, and `flash_error_table[]`. Sysfs attributes expose `aic_revision`, `bios_build`, `pcba_sn`, `update_bios`, and driver `version`.

## Control flow
Module init creates global caches, attaches the libsas transport, registers the PCI driver, and creates the driver version attribute. Probe enables the PCI device, allocates a SCSI host and adapter state, registers the host, applies chip-family setup, configures DMA masks, maps BARs or I/O ports, creates the SCB DMA pool, initializes hardware, optionally enables MSI, requests the IRQ, enables interrupts, posts ESCBs, creates device attributes, registers with libsas, and starts SCSI scanning. Removal unregisters libsas/SCSI host state, disables interrupts, kills the done-list tasklet, removes sysfs attributes, frees IRQ/MSI, turns LEDs off, hard-resets the chip, frees pending queues/resources, unmaps BARs, frees adapter state, and disables the PCI device. BIOS update sysfs store parses a command and firmware filename, validates PCI IDs, size, and checksum, then calls flash write/verify helpers.

## Dependencies
The file depends on Linux module, PCI, firmware, DMA, SCSI host, SAS ATA, and libsas APIs. It calls hardware helpers from `aic94xx_hwi.c`, register constants from `aic94xx_reg.h`, sequencer firmware release from `aic94xx_seq.h`, and SDS/flash helpers from `aic94xx_sds.h`. It defines the global caches declared in `aic94xx.h`.

## Integration points
This is the driver integration root: Kbuild links it into `aic94xx.o`, PCI IDs bind hardware, libsas callbacks point to device/task/TMF/PHY modules, SCSI host template integrates with the block/SCSI midlayer, and sysfs exposes adapter metadata and BIOS flashing. `asd_scan_start()` delegates PHY enablement to the HWI layer, while `asd_scan_finished()` waits for libsas discovery work to drain.

## Risks
Probe has many staged resources; every error label must unwind exactly the resources acquired so far. The BIOS update path accepts sysfs input and firmware data, so command parsing, file length, checksum, and PCI ID checks are important. MSI enablement is optional but IRQ request uses `IRQF_SHARED`, so mixed interrupt modes need testing. Removal must kill tasklets and timers before freeing DMA memory. Revision array lookup assumes supported revision IDs are within `asd_dev_rev`.

## Test/build signals
Build signals include module/built-in compilation and modpost resolution of PCI, libsas, SDS, sequencer, and HWI symbols. Runtime validation should cover supported and unsupported PCI IDs/revisions, memory and I/O mapping paths, 64-bit and 32-bit DMA masks, MSI on/off, probe error injection at each stage, sysfs attribute creation/removal, BIOS verify/update failure codes, scan start/finish, and clean unload with pending control PHY commands.
