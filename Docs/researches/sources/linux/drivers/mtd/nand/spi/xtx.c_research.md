# Research: sources/linux/drivers/mtd/nand/spi/xtx.c

## Purpose

This file provides XTX SPI-NAND support. It describes XT26G/XT26Q device families, two OOB layout/status schemes, and operation variants for the generic SPI-NAND core.

## Important APIs/Data Structures

- `read_cache_variants`, `write_cache_variants`, and `update_cache_variants` list supported cache operations, including quad read/write/update options.
- `xt26g0xa_ooblayout` and `xt26xxxd_ooblayout` represent two OOB organization families.
- `xt26g0xa_ecc_get_status()` and `xt26xxxd_ecc_get_status()` decode the corresponding ECC status encodings.
- `xtx_spinand_table` contains XT26G01A/G02A/G04A and XT26G/Q D-family entries with geometry, ECC requirements, QE-bit flags for A-family parts, and ECC info.
- `xtx_spinand_manufacturer` exports the manufacturer descriptor.

## Control Flow

The core matches XTX's manufacturer ID, selects a table entry using opcode-address READ ID, installs the associated operation variants and ECC info, and configures QE for entries that need quad mode. Read completion invokes the selected ECC decoder through the generic on-die ECC path.

## Dependencies

The file depends on SPI-NAND core macros, MTD OOB layout APIs, and the core's generic probing and I/O paths.

## Integration Points

The exported manufacturer descriptor is listed in `core.c`. OOB layouts and ECC callbacks are integrated through `SPINAND_ECCINFO`; table flags influence operation variant selection and quad-enable configuration.

## Risks

The A-family and D-family chips use different OOB/status behavior. Applying the wrong ECC callback can misclassify data integrity. The 4-Gbit A-family has different page/OOB geometry than smaller A-family entries, so OOB layout assumptions must remain valid.

## Test/Build Signals

Build signal is successful `xtx.o` inclusion in `spinand.o`. Runtime signals include detecting A-family and D-family IDs, selecting supported cache variants, reporting expected geometry/OOB availability, and ECC statistics matching each family's status encoding.
