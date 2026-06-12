# Research: sources/linux/drivers/mtd/nand/spi/alliancememory.c

## Purpose

This file provides Alliance Memory SPI-NAND chip support for the generic SPI-NAND core. It describes the supported part, cache operation variants, OOB layout, and vendor-specific ECC status decoding.

## Important APIs/Data Structures

- `read_cache_variants`, `write_cache_variants`, and `update_cache_variants` enumerate supported SPI MEM cache operations, including quad read/write/update variants.
- `am_ooblayout` maps ECC and free OOB regions for Alliance Memory devices.
- `am_ecc_get_status()` decodes the status register and, for high correction states, reads status register 3 through `spinand_read_reg_op()`.
- `alliancememory_spinand_table` contains `AS5F34G04SND` with `SPINAND_HAS_QE_BIT`, geometry, ECC requirements, and ECC hooks.
- `alliancememory_spinand_manufacturer` is the descriptor consumed by `core.c`.

## Control Flow

During ID detection, the core matches the Alliance Memory manufacturer ID, calls `spinand_match_and_init()` on this table, selects supported operation variants, and installs the table's OOB/ECC callbacks. Normal reads are executed by `core.c`; after a page read, the core calls `am_ecc_get_status()` through `spinand->eccinfo.get_status` to return corrected-bit counts or `-EBADMSG`.

## Dependencies

The file depends on `<linux/mtd/spinand.h>` macros and helpers, the SPI-NAND status-register definitions, and the MTD OOB layout API. It relies on the core to handle quad-enable configuration when selected variants need it.

## Integration Points

Its exported `alliancememory_spinand_manufacturer` is listed in the core manufacturer array and the Makefile aggregate. The OOB layout feeds `mtd_set_ooblayout()` through on-die ECC setup, and the ECC callback affects `mtd->ecc_stats` reporting.

## Risks

Incorrect OOB offsets can expose ECC bytes as free user OOB or hide usable metadata bytes. ECC status decoding is device-specific; wrong thresholds or status-register reads can report clean pages as failed, or underreport bitflips. Quad-capable variants depend on the core successfully setting `CFG_QUAD_ENABLE`.

## Test/Build Signals

Build signal is successful compilation into `spinand.o` with the manufacturer symbol resolved. Runtime signals are detection of `AS5F34G04SND`, selected quad or x1 operation variants, correct OOB availability, and ECC statistics changing consistently under corrected-bit and uncorrectable read tests.
