# Research: sources/linux/drivers/mtd/nand/spi/fmsh.c

## Purpose

This file supports FMSH SPI-NAND devices in the generic SPI-NAND core. It describes two chips, each with its own OOB layout, and provides custom ECC status decoding for the higher-ECC-strength part.

## Important APIs/Data Structures

- `read_cache_variants`, `write_cache_variants`, and `update_cache_variants` list supported cache operations, including quad read/program variants.
- `fm25s01a_ooblayout` and `fm25s01bi3_ooblayout` describe different OOB layouts.
- `fm25s01bi3_ecc_get_status()` decodes ECC status for `FM25S01BI3`.
- `fmsh_spinand_table` contains `FM25S01A` and `FM25S01BI3` with their geometry, ECC requirements, OOB layouts, and QE-bit flags where needed.
- `fmsh_spinand_manufacturer` exports manufacturer ID `0xa1`.

## Control Flow

The core identifies manufacturer `0xa1`, matches a device ID, installs the selected operation variants and OOB layout, and configures quad mode if the chosen variants require it. For `FM25S01BI3`, page-read completion calls the custom ECC status function; `FM25S01A` uses generic ECC status handling.

## Dependencies

The file depends on SPI-NAND core macros and MTD OOB layout APIs. It relies on `core.c` for probing, register updates, ECC enablement, and MTD operations.

## Integration Points

The exported manufacturer descriptor is consumed by the core manufacturer table. OOB and ECC callbacks feed the on-die ECC engine setup and MTD ECC statistics.

## Risks

The two chips differ in OOB size and ECC strength, so applying the wrong layout or status decoder would corrupt metadata handling or misreport failures. Quad-capable operation selection depends on controller support and correct QE-bit programming by the core.

## Test/Build Signals

Build signal is successful `fmsh.o` inclusion in `spinand.o`. Runtime signals are correct identification of both chips, expected `mtd->ecc_strength` and OOB availability, and read tests that exercise clean, corrected, and uncorrectable ECC statuses on `FM25S01BI3`.
