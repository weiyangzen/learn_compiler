# Research: sources/linux/drivers/mtd/nand/spi/toshiba.c

## Purpose

This file provides Toshiba/Kioxia SPI-NAND chip support. It contains operation variants, a shared OOB layout, custom ECC status decoding, and a broad table of TC58/TH58 devices across capacities and bus capabilities.

## Important APIs/Data Structures

- `read_cache_variants`, `write_cache_x4_variants`, `update_cache_x4_variants`, `write_cache_variants`, and `update_cache_variants` cover x1 and quad-capable program/cache operations.
- `tx58cxgxsxraix_ooblayout` maps OOB free and ECC regions.
- `tx58cxgxsxraix_ecc_get_status()` interprets Toshiba ECC status.
- `toshiba_spinand_table` lists TC58CVG/TC58CYG/TH58 and related NYG parts with geometry, OOB sizes, ECC requirements, and `SPINAND_HAS_QE_BIT` on quad-capable entries.
- `toshiba_spinand_manufacturer` exports the manufacturer descriptor.

## Control Flow

The core matches the Toshiba manufacturer ID, selects the matching table entry, filters operation variants against the SPI controller, and sets QE when selected operations require it. Page read completion calls the Toshiba ECC decoder to update corrected-bit or uncorrectable-error reporting.

## Dependencies

The file depends on SPI-NAND core macros and MTD OOB layout APIs. It relies on `core.c` for quad-enable updates, read/write/erase flow, and MTD registration.

## Integration Points

The manufacturer descriptor is part of the SPI-NAND core manufacturer array. OOB layout and ECC callbacks integrate through `SPINAND_ECCINFO`, while table flags guide bus-width configuration in the core.

## Risks

The table contains many similar part names and IDs; wrong geometry or QE flags can cause addressing errors or unsupported command selection. Shared OOB layout and ECC decoding must match all listed devices. Quad operations are only valid after successful QE-bit configuration.

## Test/Build Signals

Build signal is successful `toshiba.o` compilation. Runtime signals include detection of representative TC58 and TH58 parts, expected capacity/page/OOB reporting, successful x1 and quad operation selection according to controller support, and ECC statistics matching corrected and failed reads.
