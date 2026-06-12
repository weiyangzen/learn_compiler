# Research: sources/linux/drivers/ata/pata_sc1200.c

## Purpose
This file implements a libata PCI driver for the NS/AMD SC1200 PATA controller. It configures per-device PIO and DMA timings, works around shared timing limitations between master and slave, and registers the controller through libata's PCI BMDMA helpers.

## Important APIs/data structures
- `sc1200_clock()`: reads chipset I/O ports `0x903C/0x903D/0x901E` to derive the effective PCI clock variant used to index timing tables.
- `sc1200_set_piomode()`: programs timing dwords in PCI config space based on `adev->pio_mode`, selected port, selected device, and current clock format.
- `sc1200_set_dmamode()`: programs MWDMA or UDMA timing dwords, with special handling because master and slave partially share DMA/UDMA state.
- `sc1200_qc_issue()`: wraps `ata_bmdma_qc_issue()` so the driver can rewrite DMA timing when switching between devices that use different DMA families.
- `sc1200_qc_defer()`: serializes work across both channels by deferring if the sibling port still has active queued commands.
- `sc1200_port_ops`: derives from `ata_bmdma_port_ops` and overrides mode setup, issue, defer, and cable detection.
- `sc1200_sht`: SCSI host template using dumb PRD preparation and standard ATA DMA boundary handling.

## Control flow
`sc1200_init_one()` builds a single `ata_port_info` entry and hands probe over to `ata_pci_bmdma_init_one()`. During device setup, libata calls `sc1200_set_piomode()` and `sc1200_set_dmamode()` to write PCI config timing registers. At command issue time, `sc1200_qc_issue()` checks whether the newly selected device changes UDMA vs MWDMA usage relative to the previous device and reapplies DMA timing if needed before forwarding to libata BMDMA issue. `sc1200_qc_defer()` adds host-wide serialization on top of `ata_std_qc_defer()`.

## Dependencies
- PCI config access helpers such as `pci_read_config_dword()` and `pci_write_config_dword()`.
- Legacy port I/O via `inb()`/`inw()` for chipset clock discovery.
- libata BMDMA helpers including `ata_bmdma_qc_issue()`, `ata_std_qc_defer()`, and `ata_pci_bmdma_init_one()`.
- Standard libata data types: `struct ata_port`, `struct ata_device`, `struct ata_queued_cmd`, `struct ata_port_operations`.

## Integration points
- Registers as a `pci_driver` named `pata_sc1200` for `PCI_DEVICE_ID_NS_SCx200_IDE`.
- Exposes controller behavior to libata through `sc1200_port_ops`.
- Uses generic suspend/resume helpers `ata_pci_device_suspend` and `ata_pci_device_resume`.
- Assumes 40-wire cable detection through `ata_cable_40wire`.

## Risks
- File header explicitly notes TODOs for mode selection filtering and custom DMA cleanup, which suggests incomplete handling of edge cases.
- Shared DMA/UDMA state across devices is fragile; correctness depends on `sc1200_qc_issue()` catching device-family transitions.
- Host-wide serialization reduces concurrency and may hide controller state-machine limitations rather than fully model them.
- Clock detection depends on magic I/O ports and revision-specific behavior, which is brittle if firmware/platform setup differs.

## Test/build signals
- Built as a PCI libata module with `module_pci_driver(sc1200_pci_driver)`.
- Advertises `ATA_PIO4`, `ATA_MWDMA2`, and `ATA_UDMA2`, giving clear compile-time capability signals.
- Uses standard libata helpers and generic PM hooks, so build integration is conventional.
