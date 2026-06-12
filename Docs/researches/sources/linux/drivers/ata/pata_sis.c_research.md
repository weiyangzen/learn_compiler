# Research: sources/linux/drivers/ata/pata_sis.c

## Purpose
This file is a multi-generation SiS PATA driver that supports ATA16 through ATA133-era controllers and also exports one ATA133 port profile for reuse by the SiS SATA driver. It handles chipset identification, cable detection, timing programming across several register layouts, compatibility fixups, and resume reinitialization.

## Important APIs/data structures
- `struct sis_chipset`: ties a bridge device ID to an `ata_port_info` profile.
- `struct sis_laptop` / `sis_short_ata40()`: override cable assumptions for specific laptops with short 40-wire cabling.
- `sis_old_port_base()` / `sis_port_base()`: compute the correct PCI config register base for old and later register layouts.
- `sis_133_cable_detect()` and `sis_66_cable_detect()`: implement generation-specific cable-detection logic.
- `sis_pre_reset()`: checks enable bits and clears FIFO state before delegating to generic SFF prereset.
- `sis_set_fifo()`: enables read/write prefetch only for ATA disks because ATAPI is incompatible with that feature.
- Timing writers: `sis_old_set_piomode()`, `sis_100_set_piomode()`, `sis_133_set_piomode()`, `sis_old_set_dmamode()`, `sis_66_set_dmamode()`, `sis_100_set_dmamode()`, `sis_133_early_set_dmamode()`, and `sis_133_set_dmamode()`.
- `sis_133_mode_filter()`: masks UDMA6 if the controller's ATA133 bit is disabled.
- Multiple `ata_port_operations` and `ata_port_info` instances model the supported generations.
- `sis_fixup()`: applies chipset-family-specific PCI config changes after detection.
- `sis_init_one()`: discovers the southbridge or concealed bridge identity, picks the proper profile, applies fixups, and registers the controller.
- `sis_info133_for_sata`: exported `ata_port_info` reused externally.

## Control flow
Probe starts in `sis_init_one()`, which enables the IDE function and then searches for a matching SiS bridge device to infer controller generation. If direct detection fails, it performs one or two register-unmasking sequences to reveal concealed true IDs. Once a `sis_chipset` profile is selected, `sis_fixup()` applies family-specific latency, compatibility, and register-mode adjustments, and probe completes via `ata_pci_bmdma_init_one()`. Runtime behavior is profile-driven: libata uses the selected `ata_port_operations` to run `sis_pre_reset()`, detect cable type, apply FIFO policy, and program timing registers according to the generation-specific layout. Resume restores chipset fixups before `ata_host_resume()`.

## Dependencies
- Heavy use of PCI config access, bridge discovery, and controller-ID remapping.
- libata BMDMA core plus generic SFF prereset handling.
- The local include `"sis.h"` for SiS-specific definitions not present in this file.
- Shared integration with another driver through exported symbol `sis_info133_for_sata`.

## Integration points
- Registered as PCI driver `pata_sis` for SiS IDE IDs `0x5513`, `0x5518`, and `0x1180`.
- Exports `sis_info133_for_sata` with `EXPORT_SYMBOL_GPL`, explicitly supporting the SiS180 SATA driver.
- Uses `ata_pci_bmdma_init_one()` and generic PCI ATA PM helpers plus a custom resume re-fixup path.
- Device capabilities vary widely by chosen `ata_port_info`, from no UDMA to `ATA_UDMA6`.

## Risks
- This file contains many hardware-generation branches and concealed-ID workarounds, which increases maintenance risk.
- Some MWDMA support paths are marked unsupported or lacking datasheet coverage, especially in newer register layouts.
- `sis_fixup()` ends with `BUG()` if an unexpected profile reaches it.
- Cable detection includes laptop-specific exceptions; incorrect matching would undercut safe mode selection.
- One path writes a dword timing value back with `pci_write_config_byte()` in `sis_133_set_piomode()`, which is worth scrutiny because the surrounding code treats the register as 32-bit.

## Test/build signals
- Large static profile matrix clearly signals generation coverage from ATA16/33 to ATA133.
- Build integration is standard libata PCI registration plus exported symbol support.
- Resume logic explicitly reapplies fixups, indicating configuration loss across power transitions is expected.
