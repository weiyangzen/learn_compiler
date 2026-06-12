# Research: sources/linux/drivers/ata/pata_hpt37x.c

## Purpose
- Implements a libata PCI driver for HighPoint HPT370/HPT370A/HPT372/HPT302/HPT371/HPT372A/HPT374 parallel ATA controllers.
- Bridges generic libata probing and request handling with controller-specific timing tables, cable detection, DMA engine workarounds, and PCI clock/DPLL setup.

## Important APIs and Data Structures
- `struct hpt_clock` maps an ATA transfer mode to a 32-bit controller timing word.
- `struct hpt_chip` describes per-variant naming, PCI clock probe base, and timing table families.
- Key hooks are `hpt37x_find_mode()`, `hpt37x_set_piomode()`, `hpt37x_set_dmamode()`, `hpt37x_pre_reset()`, `hpt37x_cable_detect()`, `hpt370_bmdma_stop()`, and `hpt37x_bmdma_stop()`.
- Multiple `ata_port_operations` tables (`hpt370_port_ops`, `hpt370a_port_ops`, `hpt302_port_ops`, `hpt372_port_ops`, `hpt374_fn1_port_ops`) encode per-chip quirks.

## Control Flow
- Module entry is `module_pci_driver(hpt37x_pci_driver)`, which routes matched PCI devices into `hpt37x_init_one()`.
- `hpt37x_init_one()` identifies the exact chip and revision, measures the PCI clock, selects or calibrates DPLL-backed timing tables, chooses the proper `ata_port_info`, and hands off to libata activation.
- During probe/reset, `hpt37x_pre_reset()` first verifies per-port enable bits, resets the controller state machine, disables problematic interrupt prediction modes, and then defers to `ata_sff_prereset()`.
- Mode programming goes through `hpt37x_set_mode()`, which merges the selected timing word into per-device PCI config registers with different masks for PIO, MWDMA, and UDMA.
- DMA completion paths split by generation: HPT370 uses a full engine reset sequence if ACTIVE sticks, while later parts use status-bit-driven cleanup in `hpt37x_bmdma_stop()`.

## Dependencies
- Depends on PCI config-space access, libata SFF/BMDMA helpers, and standard ATA identify/timing helpers from `<linux/libata.h>`.
- Uses device model matching via `pci_device_id` and optional resume plumbing through libata PCI helpers.

## Integration Points
- Integrates with the libata core through `ata_bmdma_port_ops`, `ata_host_activate()`, `ata_bmdma_interrupt`, and `ATA_BMDMA_SHT(DRV_NAME)`.
- Integrates with PCI firmware state through repeated `pci_read_config_*` / `pci_write_config_*` accesses for cable detect, mode select, clock routing, and engine reset.
- Uses model blacklist data (`bad_ata33`, `bad_ata100_5`) to restrict advertised modes for known-problem drives and SATA bridge combinations.

## Risks
- The driver is timing-table heavy; wrong PCI clock classification or bad DPLL calibration can misprogram every transfer mode.
- DMA engine recovery is controller-generation specific and exists because hardware can leave ACTIVE or status bits stuck; regressions here would surface as hangs or false error completion.
- Several behaviors are based on errata and drive/model blacklists rather than capability discovery, so unknown devices may still expose marginal combinations.

## Test/Build Signals
- Build signal is successful compilation of the PCI driver and its `CONFIG_PM_SLEEP` resume path; there are no dedicated unit tests in the file.
- Runtime signals include `ata_print_version_once()`, libata port registration, and warnings emitted when broken drive models force UDMA filtering.
- Resume coverage specifically depends on `ata_pci_device_do_resume()` plus chip reinitialization in the PCI resume path.
