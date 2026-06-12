# Research: sources/linux/drivers/ata/pata_serverworks.c

## Purpose
This file implements libata support for several ServerWorks PATA chipsets: OSB4, CSB5, CSB6, CSB6 third-channel variants, and HT1000. It combines chipset fixups, cable detection quirks, mode filtering for known-bad devices, timing programming, and resume-time reinitialization.

## Important APIs/data structures
- `struct sv_cable_table`: maps device/subvendor combinations to cable detection functions.
- `serverworks_cable_detect()`: dispatches to OEM-specific or generic cable logic.
- `oem_cable()`: derives cable type from subsystem-device top bits used by Dell and Sun systems.
- `serverworks_osb4_filter()`: disables all UDMA for ATA disks on OSB4 due to a FIFO bug.
- `serverworks_csb_filter()`: disables UDMA5 on a hardcoded list of problematic Seagate models.
- `serverworks_set_piomode()` / `serverworks_set_dmamode()`: program timing and UDMA enable/config registers.
- `serverworks_fixup_*()`: chipset-family-specific init paths that enable DMA/UDMA capability or third-channel setup.
- `serverworks_init_one()`: picks `ata_port_info`, host template, dummy ports, and fixup path based on PCI device/revision.
- Port ops split between `serverworks_osb4_port_ops` and `serverworks_csb_port_ops`.

## Control flow
Probe begins in `serverworks_init_one()`, which enables the device, runs `serverworks_fixup()`, then selects one of several `ata_port_info` profiles based on controller family and revision. OSB4 may fall back to a no-UDMA profile if fixup fails. CSB5/CSB6 paths may upgrade to a UDMA5 profile if `serverworks_fixup_csb()` reports a sufficiently new revision; the special CSB6 third-channel device masks out a second port with `ata_dummy_port_info`. After registration through `ata_pci_bmdma_init_one()`, libata invokes timing callbacks and mode filters during device setup and transfer-mode selection. On resume, `serverworks_reinit_one()` replays the fixup before resuming the ATA host.

## Dependencies
- PCI config space access, including direct bridge discovery with `pci_get_device()`.
- libata BMDMA helpers and capability negotiation.
- ATA identify parsing through `ata_id_c_string()` for device-model-specific filtering.
- PM support through `ata_pci_device_do_resume()` and `ata_host_resume()`.

## Integration points
- Registered as PCI driver `pata_serverworks` for OSB4/CSB5/CSB6/HT1000 IDE functions.
- Integrates with libata via custom `ata_port_operations` and different SCSI host templates.
- Uses standard `ata_pci_remove_one` teardown.
- Device-specific behavior depends on bridge functions and subsystem IDs outside the immediate IDE function.

## Risks
- Multiple families share the same file with many chipset-specific branches, making regressions in fixup logic plausible.
- `serverworks_cable_detect()` ends in `BUG()` if no table entry matches; unexpected IDs would crash rather than degrade gracefully.
- CSB device filtering depends on exact ATA model strings and only covers a narrow known-bad list.
- Third-channel and bridge-side initialization uses undocumented or NDA-only registers, which is inherently fragile.

## Test/build signals
- Uses standard `module_pci_driver` and libata PCI helpers.
- Exposes distinct capability masks from no UDMA through `ATA_UDMA5`.
- Includes explicit resume reinitialization path, signaling known state loss across sleep.
