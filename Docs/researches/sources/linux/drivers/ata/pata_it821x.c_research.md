# Research: sources/linux/drivers/ata/pata_it821x.c

## Purpose
- Implements libata support for ITE IT8211/IT8212 and RDC D1010 controllers, including the unusual dual personality of IT8212: pass-through IDE mode or firmware-managed “smart” RAID mode.
- Encapsulates both ordinary timing programming for bypass mode and firmware-aware restrictions, identify-data fixups, and vendor-command handling for smart mode.

## Important APIs and Data Structures
- `struct it821x_dev` stores per-port operating mode (`smart`), revision-specific errata state (`timing10`), chosen clock source, desired clock preferences, and cached PIO/MWDMA/UDMA timing words.
- Timing helpers include `it821x_program()`, `it821x_program_udma()`, `it821x_clock_strategy()`, `it821x_passthru_set_piomode()`, and `it821x_passthru_set_dmamode()`.
- Smart-mode hooks include `it821x_smart_qc_issue()`, `it821x_smart_set_mode()`, `it821x_dev_config()`, `it821x_read_id()`, `it821x_firmware_command()`, and `it821x_probe_firmware()`.
- Three `ata_port_operations` tables separate smart mode, pass-through mode, and RDC-specific cable detection.

## Control Flow
- `it821x_init_one()` enables the PCI device, optionally forces bypass mode with `it821x_disable_raid()`, reads config register `0x50`, chooses smart/pass-through/RDC port ops, and delegates host setup to `ata_pci_bmdma_init_one()`.
- `it821x_port_start()` allocates the per-port private state, detects smart mode and revision-0x10 errata, derives the initial 50/66 MHz clock choice, and optionally queries firmware metadata for smart-mode arrays.
- In pass-through mode, libata mode setting populates cached timing words and clock preferences; request issue and DMA start/stop paths then swap shared timing registers at the right moments.
- In smart mode, `it821x_smart_qc_issue()` whitelists only firmware-supported ATA commands, `it821x_smart_set_mode()` preserves firmware-selected DMA/PIO behavior instead of retuning the controller, and `it821x_read_id()` clears or repairs feature bits so the OS does not send unsupported commands.
- ATAPI DMA is filtered by `it821x_check_atapi_dma()` based on payload size, smart-mode restrictions, and revision-specific errata.

## Dependencies
- Depends on PCI config-space access, libata BMDMA request flow, ATA identify parsing, and kmalloc-backed private buffers for firmware commands.
- Uses both generic ITE IDs and RDC-specific handling, with behavior partly controlled by the module parameter `noraid`.

## Integration Points
- Integrates with libata through custom `ata_port_operations`, `ATA_BMDMA_SHT(DRV_NAME)`, `ata_pci_bmdma_init_one()`, and per-device identify/mode hooks.
- Integrates with the controller firmware in smart mode through direct controller commands (`0xFA`, `0xFC`) that bypass normal drive-facing ATA semantics.
- Exposes user-visible behavior through probe logs reporting controller mode, RAID volumes, rebuild state, and forced bypass mode.

## Risks
- The controller has multiple documented errata: shared timing registers, shared clock source per channel, broken long LBA48 writes in smart mode, revision-0x10 DMA limitations, and incomplete identify data from firmware.
- Smart mode is not a transparent ATA transport; allowing the wrong command set would corrupt firmware state or hang the controller.
- The driver mixes controller-facing and drive-facing command paths, so mistakes in mode detection or identify fixups could be hard to diagnose.

## Test/Build Signals
- Build signals include successful compilation of all three port-op tables, firmware helper paths, and PM resume handling.
- Runtime signals include probe-time mode reporting, firmware version/disk layout dumps for smart mode, and warnings when revision-0x10 workarounds are enabled.
- There are no selftests; validation requires both pass-through and smart-mode hardware because the code paths are materially different.
