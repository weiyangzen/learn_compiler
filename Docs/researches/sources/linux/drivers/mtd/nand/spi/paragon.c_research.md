# Research: sources/linux/drivers/mtd/nand/spi/paragon.c

## Purpose

This file adds Paragon SPI-NAND support for `PN26G01A` and `PN26G02A`. It provides operation variants, OOB layout, and vendor-specific ECC status interpretation.

## Important APIs/Data Structures

- `read_cache_variants`, `write_cache_variants`, and `update_cache_variants` describe supported x1/x2/x4 cache operations.
- `pn26g0xa_ooblayout` maps OOB ECC and free areas.
- `pn26g0xa_ecc_get_status()` decodes ECC status into corrected-bit counts or `-EBADMSG`.
- `paragon_spinand_table` contains 1-Gbit and 2-Gbit entries with 128-byte OOB, 8-bit/512 ECC requirements, and shared ECC info.
- `paragon_spinand_manufacturer` exports the descriptor to the core.

## Control Flow

The core matches Paragon's manufacturer ID, picks the table entry by READ ID, installs operation variants and ECC metadata, and performs normal page I/O. After reads, the generic on-die ECC engine calls `pn26g0xa_ecc_get_status()` to update MTD bitflip/error accounting.

## Dependencies

The file depends on SPI-NAND core macros and MTD OOB layout APIs. It relies on `core.c` for command execution, ECC enable/disable, and MTD registration.

## Integration Points

The manufacturer descriptor is linked into `spinand.o` and listed in `core.c`. OOB and ECC hooks are integrated through `SPINAND_ECCINFO`.

## Risks

Both supported parts share status decoding and OOB layout; datasheet differences would require separate entries. ECC status decoding affects data-integrity decisions, especially the threshold between corrected and uncorrectable reads.

## Test/Build Signals

Build signal is successful inclusion of `paragon.o`. Runtime signals include detection of both PN26G IDs, expected geometry/OOB availability, and ECC statistics that match corrected and failed read cases.
