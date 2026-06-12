# Research: sources/linux/drivers/mtd/nand/spi/macronix.c

## Purpose

This file supports Macronix SPI-NAND devices. It describes many MX3x parts, vendor operations, private state, ECC-status handling, continuous-read support, and read-retry configuration.

## Important APIs/Data Structures

- `struct macronix_priv` stores private vendor state used by status and continuous-read operations.
- `read_cache_variants`, `write_cache_variants`, `update_cache_variants`, and `macronix_ops` describe core and vendor SPI MEM operations.
- `mx35lfxge4ab_ooblayout` maps OOB free/ECC regions for the supported table.
- `macronix_get_eccsr()`, `macronix_ecc_get_status()`, `macronix_set_cont_read()`, and `macronix_set_read_retry()` implement vendor-specific behavior.
- `macronix_spinand_table` contains many MX35/MX31/MX3UF entries with plane-select flags, QE-bit flags, vendor ops, and read-retry metadata.
- `macronix_spinand_init()` and cleanup manage `spinand->priv`.

## Control Flow

The core matches Macronix IDs, validates required vendor operations, selects read/write/update cache variants, and installs flags and callbacks. Manufacturer init allocates private data. During reads, the core calls the Macronix ECC decoder, and on uncorrectable reads may use the table's read-retry callback. If continuous read is available, `core.c` can enable/disable it through `macronix_set_cont_read()`.

## Dependencies

The file depends on SPI-NAND core helpers, SPI MEM operation validation, MTD OOB layout APIs, and vendor feature-register access through exported core register helpers. Read retry also depends on `core.c` retry loops in `spinand_mtd_regular_page_read()`.

## Integration Points

The manufacturer descriptor is part of the core manufacturer scan list. Vendor operation arrays are used by `spinand_support_vendor_ops()` as capability checks. Read-retry and continuous-read callbacks plug into the generic read path, while plane-select flags affect core column/address construction.

## Risks

The table combines single-plane and multi-plane devices; wrong plane-select flags can address the wrong plane. Read retry is only attempted after ECC failure, so incorrect retry counts or mode programming can mask or worsen read errors. Vendor private state must exist before callbacks use it. Continuous read must be disabled reliably to avoid OOB/bad-block-marker visibility problems.

## Test/Build Signals

Build signal is clean `macronix.o` linkage. Runtime signals include detection of representative MX35/MX31/MX3UF parts, successful vendor-op capability checks, correct plane addressing on multi-plane devices, ECC and read-retry behavior under stressed reads, and successful suspend/resume when ODTR or vendor modes are configured.
