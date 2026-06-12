# Research: sources/linux/drivers/mtd/spi-nor/gigadevice.c

## Purpose

`gigadevice.c` registers GigaDevice SPI NOR parts and one part-specific BFPT fixup. It supplies static metadata for older GD25Q/GD25LQ devices and corrects quad-enable handling for early GD25Q256C SFDP revisions.

## Important APIs/Data Structures

- `gigadevice_nor_parts[]` lists GD25Q16/32/64/128/256 and GD25LQ32/64/128D entries.
- Most fixed-size entries mark `SPI_NOR_HAS_LOCK | SPI_NOR_HAS_TB` and no-SFDP support for 4 KiB erase, dual read, and quad read.
- `gd25q256` has no fixed size, uses SFDP, declares top/bottom lock bit position with `SPI_NOR_TB_SR_BIT6`, supplies `SPI_NOR_4B_OPCODES`, and attaches `gd25q256_fixups`.
- `gd25q256_post_bfpt()` checks BFPT version and sets `params->quad_enable = spi_nor_sr1_bit6_quad_enable` for JESD216 rev 1.0 tables that lack QER.
- `spi_nor_gigadevice` exports the manufacturer descriptor without manufacturer-wide fixups.

## Control Flow

The core matches a GigaDevice ID and initializes parameters. For fixed-size entries, no-SFDP flags supply erase and read capabilities. For `gd25q256`, SFDP parsing runs; after BFPT parsing, `spi_nor_post_bfpt_fixups()` invokes `gd25q256_post_bfpt()` and may override the quad-enable method before final setup selects quad reads/programs.

## Dependencies

The file includes `linux/mtd/spi-nor.h` and `core.h`. The fixup depends on `sfdp.h` BFPT revision constants and on the quad-enable helper implemented in `core.c`.

## Integration Points

- Static locking flags integrate with common status-register locking and MTD lock operations.
- `gd25q256` relies on SFDP parsing plus the post-BFPT fixup to select valid quad behavior.
- 4-byte opcode fixup flags feed `spi_nor_init_fixup_flags()` and final address/opcode selection.

## Risks

- The BFPT revision conditional assumes only GD25Q256C needs SR1 bit 6 quad enable; new variants with broken QER may need additional logic.
- Lock/TB flags must match each part’s status-register layout or MTD locking can protect the wrong region.
- Older table entries with fixed size and no-SFDP flags will not learn newer capabilities unless entries are converted to SFDP or extended.

## Test/Build Signals

- Build confirms BFPT fixup signature and exported `spi_nor_gigadevice`.
- On GD25Q256C, debugfs should show quad-capable reads with the SR1 bit 6 enable path selected after BFPT parsing.
- Lock/unlock, 4 KiB erase, and dual/quad read tests should cover the statically described devices.
