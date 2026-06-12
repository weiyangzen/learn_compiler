# Research: sources/linux/drivers/mtd/spi-nor/issi.c

## Purpose

`issi.c` registers ISSI, Integrated Silicon Solution, and PMC-style SPI NOR parts. It provides manufacturer-wide quad-enable defaults, part-specific address-width correction for 256 Mbit ISSI parts, and a late fixup for PMC 4 KiB erase opcode differences.

## Important APIs/Data Structures

- `issi_nor_parts[]` lists PMC PM25LV, IS25CD, PM25LQ, IS25LQ, IS25LP, and IS25WP devices.
- `issi_nor_default_init()` sets `params->quad_enable = spi_nor_sr1_bit6_quad_enable` for the manufacturer.
- `is25lp256_post_bfpt_fixups()` corrects BFPT address-byte data by setting `params->addr_nbytes = 4` when the BFPT claims 3-byte-only addressing for `is25lp256`/`is25wp256`.
- `pm25lv_nor_late_init()` changes 4 KiB erase opcodes to `SPINOR_OP_BE_4K_PMC`.
- `pm25lv_nor_fixups` and `is25lp256_fixups` attach part-specific hooks; `issi_fixups` attaches the manufacturer default hook.
- `is25wp256` marks `SPI_NOR_QUAD_PP` and `SPI_NOR_4B_OPCODES`, while several legacy entries use `SECT_4K`, dual read, and quad read no-SFDP flags.

## Control Flow

During initialization, the manufacturer default hook sets the quad-enable method before SFDP/no-SFDP data is applied. For PM25LV entries, late init scans the erase map and rewrites any 4 KiB erase type to the PMC opcode. For IS25LP/WP 256 Mbit entries, BFPT parsing can call the post-BFPT fixup to correct address width before `spi_nor_setup()` finalizes address bytes and opcode selection.

## Dependencies

The file depends on `linux/mtd/spi-nor.h`, `core.h`, and BFPT macros from `sfdp.h` through `core.h`. It calls helpers implemented in `core.c` for quad enable and page-program setting.

## Integration Points

- Manufacturer descriptor `spi_nor_issi` is consumed by `core.c`.
- Fixups are called by `spi_nor_manufacturer_init_params()`, `spi_nor_post_bfpt_fixups()`, and `spi_nor_late_init_params()`.
- Erase-map mutation affects final MTD erase behavior after SFDP/no-SFDP initialization.
- 4-byte opcode fixup flags feed address/opcode selection for high-density ISSI parts.

## Risks

- Manufacturer-wide SR1 bit 6 quad enable may be too broad if future ISSI-compatible parts use different QE semantics.
- The PM25LV late fixup rewrites all 4 KiB erase types found in the map; this assumes any such erase type belongs to the PMC-specific opcode.
- Address-width correction only triggers for a specific BFPT bit pattern; other malformed SFDP data would still require new fixups.

## Test/Build Signals

- Build validates all fixup signatures and `spi_nor_issi` export.
- PM25LV debugfs should show 4 KiB erase opcode `SPINOR_OP_BE_4K_PMC` rather than the standard opcode.
- IS25LP/WP256 probe should select 4-byte addressing/opcodes despite incorrect BFPT address-byte data.
- Quad read/program tests should validate SR1 bit 6 QE behavior on supported entries.
