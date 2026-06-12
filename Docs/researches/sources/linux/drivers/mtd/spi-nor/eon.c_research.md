# Research: sources/linux/drivers/mtd/spi-nor/eon.c

## Purpose

`eon.c` registers static flash metadata for Eon/EN SPI NOR parts. It contains only a `flash_info` table and the exported `spi_nor_eon` manufacturer descriptor used by the core JEDEC/name matching path.

## Important APIs/Data Structures

- `eon_nor_parts[]` lists EN25P, EN25Q, EN25F, EN25S, and EN25QH devices with JEDEC IDs, legacy names, known sizes, and selected no-SFDP capabilities.
- Entries use `SNOR_ID()` for JEDEC byte sequences and size constants such as `SZ_4M`, `SZ_8M`, and `SZ_16M`.
- `no_sfdp_flags` marks legacy capabilities such as uniform 4 KiB erase (`SECT_4K`) and dual read (`SPI_NOR_DUAL_READ`) where static data must supplement or replace SFDP.
- The final `en25qh256` entry has an ID and name but no size, causing `spi_nor_needs_sfdp()` to require SFDP parsing.
- `spi_nor_eon` publishes `.name`, `.parts`, and `.nparts` without manufacturer fixups.

## Control Flow

There are no functions in this file. During `spi_nor_match_id()` or `spi_nor_match_name()`, `core.c` walks `spi_nor_eon.parts`; matching entries seed `nor->info` and, where the size is nonzero, the legacy/default initialization path. If an entry lacks size, the core treats SFDP as mandatory for density and capabilities.

## Dependencies

The file includes public `linux/mtd/spi-nor.h` for size constants and protocol/flag definitions and `core.h` for `flash_info`, `SNOR_ID()`, and `struct spi_nor_manufacturer`. It depends on `core.c` including `&spi_nor_eon` in the manufacturer list.

## Integration Points

- Used by JEDEC ID detection and legacy modalias/name matching.
- Static flags feed `spi_nor_no_sfdp_init_params()` and `spi_nor_init_flags()` in `core.c`.
- No fixups means all behavioral corrections must come from generic defaults, no-SFDP flags, or SFDP data.

## Risks

- Entries without `no_sfdp_flags` rely on defaults plus SFDP availability where size is zero; older devices with incomplete SFDP may need future fixups.
- Misstated size or erase flags would directly affect MTD geometry and erase command selection.
- No manufacturer hook exists here to correct shared Eon quirks, so any part-specific issue requires adding fixups and wiring them to entries.

## Test/Build Signals

- Build validates the exported `spi_nor_eon` symbol consumed by `core.c`.
- Runtime detection should show Eon JEDEC IDs matching these entries and MTD sizes matching the table or SFDP for zero-sized entries.
- Flash read/erase tests on entries with `SECT_4K` should verify that the selected erase map includes 4 KiB erase support.
