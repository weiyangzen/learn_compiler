# Research: sources/linux/drivers/ata/pata_ali.c

## Purpose
`pata_ali.c` supports multiple generations of ALi/ULi PATA controllers whose capabilities vary sharply by revision. The driver selects different libata port operation sets for early PIO-only parts, DMA-capable revisions, and later UDMA66/100/133 variants, while layering in cable quirks, ATAPI-DMA restrictions, and bridge-specific reset behavior.

## Important APIs and data structures
- The global `ali_isa_bridge` reference lets the driver coordinate with the ALi ISA bridge for cable and reset side effects.
- `ali_cable_override()` and `cable_dmi_table` encode platform-specific cable quirks.
- `ali_program_modes()` is the central PCI register writer for command/data/UDMA timing state.
- `ali_set_piomode()` and `ali_set_dmamode()` compute merged timings with peer devices and manage FIFO state through `ali_fifo_control()`.
- `ali_check_atapi_dma()`, `ali_warn_atapi_dma()`, and `ali_lock_sectors()` enforce conservative ATAPI and old-controller limits.
- `ali_init_chipset()` performs revision-specific controller and bridge programming.
- Multiple `ata_port_operations` instances (`ali_early_port_ops`, `ali_20_port_ops`, `ali_c2_port_ops`, `ali_c4_port_ops`, `ali_c5_port_ops`) capture behavior changes by revision.

## Control flow
1. Module init grabs the ALi ISA bridge and registers the PCI driver.
2. `ali_init_one()` enables the device, classifies it by PCI revision, chooses an `ata_port_info`, and optionally upgrades old rev-0x20 hardware to UDMA if the ISA bridge reports support logic.
3. `ali_init_chipset()` programs controller registers, enables cable/UDMA support, adjusts CD-ROM DMA behavior, and clears simplex state.
4. Runtime mode setup goes through `ali_set_piomode()` or `ali_set_dmamode()`, which merge timing constraints across both devices on the channel and then call `ali_program_modes()`.
5. Reset/postreset behavior may include `ali_c2_c3_postreset()`, which toggles ISA-bridge tristate bits before standard `ata_sff_postreset()`.

## Dependencies
The file depends on libata timing helpers, PCI config-space access, DMI-based quirk detection, and standard ATA BMDMA/SFF host paths. It uses `ata_bmdma32_port_ops` for DMA-capable revisions and falls back to `ata_sff_port_ops` on early parts.

## Integration points
Integration is revision-driven: one source file fronts several hardware generations and swaps libata policies via `ata_port_info`. It also integrates with generic PCI PM via `ali_reinit_one()` and with userspace configuration through the `atapi_dma` module parameter.

## Risks
This driver carries a large quirk surface: revision-specific timing layouts, ISA bridge coupling, cable-detect exceptions, and known ATAPI DMA reliability issues. Misclassifying revision support or bridge state can expose unsupported UDMA modes. The comments also admit documentation gaps and unresolved behavior for older ATAPI combinations, so regressions are likely around mixed ATA/ATAPI channels and resume.

## Test/build signals
Build signals include explicit module init/exit, PCI probe/resume registration, and several debug/warn paths for unsafe ATAPI DMA. There are no embedded tests; confidence comes from successful revision selection, correct cable reporting, and runtime stability across PIO, MWDMA, UDMA, and suspend/resume flows.
