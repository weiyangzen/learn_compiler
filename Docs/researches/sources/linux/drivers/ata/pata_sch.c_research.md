# Research: sources/linux/drivers/ata/pata_sch.c

## Purpose
This file provides libata support for Intel SCH PATA controllers. Its main job is to program timing and DMA mode bits in PCI config space and register the controller using standard BMDMA libata infrastructure.

## Important APIs/data structures
- Register definitions `D0TIM`, `D1TIM`, `PM`, `MDM`, `UDM`, `PPE`, and `USD` model the controller's PCI timing registers.
- `sch_set_piomode()`: updates PIO mode bits and the prefetch/post-enable bit for ATA disks.
- `sch_set_dmamode()`: programs either synchronous UDMA (`USD` + `UDM`) or MWDMA (`MDM`) fields.
- `sch_port_info`: exposes `ATA_PIO4`, `ATA_MWDMA2`, `ATA_UDMA5`, slave support, and the `sch_pata_ops` callbacks.
- `sch_sht`: standard BMDMA-oriented SCSI host template.

## Control flow
`sch_init_one()` prints the driver version and hands the controller to `ata_pci_bmdma_init_one()`. During libata mode configuration, `sch_set_piomode()` reads the selected device timing register, rewrites the PIO mode field, and enables PPE only for disk devices. `sch_set_dmamode()` similarly rewrites the DMA portion of the same register, selecting UDMA or MWDMA encoding based on `adev->dma_mode`.

## Dependencies
- PCI configuration access routines.
- libata PCI BMDMA core and base data structures.
- Device class information from libata to distinguish ATA disks from ATAPI or other classes when setting `PPE`.

## Integration points
- Registered as PCI driver `pata_sch` for `PCI_DEVICE_ID_INTEL_SCH_IDE`.
- Hooks into libata with `sch_pata_ops`, inheriting from `ata_bmdma_port_ops`.
- Uses generic PCI ATA suspend and resume helpers.
- Declares unknown cable type via `ata_cable_unknown`, leaving cable policy to higher layers/platform assumptions.

## Risks
- Cable detection is intentionally unknown, so negotiated UDMA capability may depend on external policy rather than controller-native detection.
- The file assumes all non-UDMA DMA requests are MWDMA because SWDMA is masked out elsewhere.
- The driver is compact and straightforward, but it relies on exact datasheet bit layout in shared timing registers for both devices.

## Test/build signals
- Cleanly integrates as a small PCI libata module via `module_pci_driver`.
- Capability mask exposes up to `ATA_UDMA5`.
- No private suspend/resume complexity beyond standard libata PCI helpers.
