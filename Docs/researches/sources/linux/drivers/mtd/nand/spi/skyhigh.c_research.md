# Research: sources/linux/drivers/mtd/nand/spi/skyhigh.c

## Purpose

This file supports SkyHigh SPI-NAND devices. It defines chip metadata, OOB layout, ECC status decoding, and manufacturer initialization for S35ML parts that use no raw-access mode.

## Important APIs/Data Structures

- `read_cache_variants`, `write_cache_variants`, and `update_cache_variants` define available cache operation paths.
- `skyhigh_spinand_ooblayout` maps ECC and free bytes.
- `skyhigh_spinand_ecc_get_status()` decodes vendor ECC status.
- `skyhigh_spinand_table` lists `S35ML01G301`, `S35ML01G300`, `S35ML02G300`, and `S35ML04G300`, all with `SPINAND_NO_RAW_ACCESS`.
- `skyhigh_spinand_init()` performs manufacturer-specific initialization.
- `skyhigh_spinand_manufacturer` exports the descriptor.

## Control Flow

The core matches the SkyHigh manufacturer ID and initializes a matching S35ML table entry. Manufacturer init runs before the core configures normal I/O. Because entries set `SPINAND_NO_RAW_ACCESS`, raw ECC-disabled requests can be rejected, and bad-block marker paths may retry using ECC-protected OOB access.

## Dependencies

The file depends on SPI-NAND core helpers, MTD OOB layout APIs, and the core's special handling of `SPINAND_NO_RAW_ACCESS` in ECC prepare and bad-block paths.

## Integration Points

The manufacturer descriptor is included in `core.c`'s manufacturer list. Its no-raw-access flag directly affects generic read/write and bad-block-marker handling, while the ECC callback feeds MTD ECC accounting.

## Risks

No raw access means tools expecting raw OOB behavior may fail or see ECC-mediated data. The unusual ECC requirement of 6 bits per 32 bytes must be represented correctly in the NAND ECC configuration. Incorrect init sequencing could leave the device in an inaccessible protection or feature state.

## Test/Build Signals

Build signal is clean `skyhigh.o` compilation. Runtime signals include detection of S35ML devices, raw requests returning expected unsupported behavior, bad-block checks succeeding through the ECC fallback, and correct ECC statistics from the vendor decoder.
