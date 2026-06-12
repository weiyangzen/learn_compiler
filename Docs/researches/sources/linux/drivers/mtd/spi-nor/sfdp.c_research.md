# Research: sources/linux/drivers/mtd/spi-nor/sfdp.c

## Purpose

`sfdp.c` reads and parses JEDEC Serial Flash Discoverable Parameters for SPI NOR flashes. It fills `nor->params` with density, address mode, read/program capabilities, erase maps, quad-enable methods, 4-byte opcodes, Octal DTR settings, soft-reset support, volatile register offsets, and cached raw SFDP data for later reporting.

## Important APIs/Data Structures

- Public functions: `spi_nor_check_sfdp_signature()` validates that RDSFDP returns the SFDP signature; `spi_nor_parse_sfdp()` parses the full SFDP header and tables.
- Local wire-format structs: `struct sfdp_header`, `struct sfdp_bfpt_read`, `struct sfdp_bfpt_erase`, and `struct sfdp_4bait`.
- Table IDs include BFPT, Sector Map Parameter Table, 4-byte Address Instruction Table, xSPI Profile 1.0, SCCR Map, and SCCR multi-chip offsets.
- BFPT parser `spi_nor_parse_bfpt()` derives density, address bytes, fast-read modes, erase types, page size, QER/quad-enable procedure, 4-byte address-mode method, soft reset, 1-1-8/1-8-8 reads, command extension, and byte order.
- SMPT parser builds non-uniform erase maps from detection descriptors and map descriptors, with fixup hooks for variable dummy cycles and map ID.
- 4BAIT parser converts supported commands to 4-byte opcodes and marks `SNOR_F_HAS_4BAIT`.
- Profile 1 parser fills 8D-8D-8D read/program capabilities and RDSR dummy/address requirements.
- SCCR parsers populate volatile register offsets and die counts and can set volatile I/O-mode enable flags.

## Control Flow

`spi_nor_parse_sfdp()` reads the SFDP header, validates signature and BFPT identity, reads additional parameter headers once, computes a bounded raw SFDP cache size, reads and stores the raw SFDP dwords in `nor->sfdp`, selects the newest BFPT header, and parses BFPT first. It then iterates optional parameter headers and calls table-specific parsers; optional parser failures warn but do not discard successful BFPT data. Finally it invokes post-SFDP fixups.

Raw SFDP reads temporarily force RDSFDP opcode, 3 address bytes, and 8 dummy cycles through `spi_nor_read_sfdp()`, preserving and restoring normal read settings. BFPT erase types are sorted by size and erase masks are remapped accordingly. SMPT may perform flash reads using detection commands to choose the active map. 4BAIT only takes over when read, program, and erase 4-byte command coverage is complete enough for the common address-byte model.

## Dependencies

The file depends on bitfield helpers, sorting, allocation, public SPI NOR definitions, `core.h`, and `sfdp.h`. It calls core helpers for data reads, erase/read/program settings, quad-enable functions, 4-byte address-mode helpers, 3-to-4 opcode conversion, erase-mask mutation, uniform erase map initialization, and manufacturer/part fixup hooks.

## Integration Points

- Called from `spi_nor_init_params()` when `flash_info.size == 0` or through the deprecated legacy path when static flags suggest SFDP may improve data.
- Manufacturer and part fixups hook into BFPT, SMPT, and post-SFDP processing through `struct spi_nor_fixups`.
- Cached raw SFDP data is later consumed by sysfs/debug/reporting code outside this file.
- Parsed erase maps feed `core.c` MTD erase-region setup and runtime erase planning.
- Parsed xSPI and SCCR data feed Octal DTR mode switching in manufacturer files and `core.c`.

## Risks

- SFDP data is hardware-provided and can be incomplete or wrong; the parser must bound allocation, tolerate optional-table failures, and rely on fixups for known bad tables.
- 4BAIT conversion is all-or-nothing for read/program/erase coverage because `nor->addr_nbytes` is shared by hooks.
- Non-uniform erase maps require careful erase-type sorting and mask remapping; mistakes cause erase rejection or unsafe erase command selection.
- SMPT detection commands temporarily modify normal read settings and perform live flash reads; state restoration is critical.
- Optional parser failures are downgraded to warnings, so partial capabilities may persist and need hardware validation.

## Test/Build Signals

- Build coverage should include SFDP-enabled SPI NOR with sort and bitfield APIs.
- Probe/debugfs should show raw SFDP-derived size, page size, selected protocols, 4-byte address behavior, erase maps, and optional Octal DTR capabilities.
- Tests should cover legacy JESD216 BFPT, rev B/C/D BFPT extensions, non-uniform SMPT maps, 4BAIT-enabled high-density parts, xSPI Profile 1.0 parts, and malformed optional tables.
- Known-bad vendor SFDP tables should be tested with manufacturer/part fixups to confirm final parameters are corrected.
