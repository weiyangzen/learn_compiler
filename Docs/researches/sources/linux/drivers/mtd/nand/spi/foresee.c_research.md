# Research: sources/linux/drivers/mtd/nand/spi/foresee.c

## Purpose

This file adds Foresee SPI-NAND device support. It defines operation variants, a shared OOB layout, and custom ECC status decoders for several Foresee 1-Gbit and 2-Gbit parts.

## Important APIs/Data Structures

- `read_cache_variants`, `write_cache_variants`, and `update_cache_variants` expose x1/x2/x4 cache operations.
- `f35sqa002g_ooblayout` maps the OOB ECC and free regions.
- `f35sqa002g_ecc_get_status()` and `f35sqb002g_ecc_get_status()` decode vendor-specific ECC status values.
- `foresee_spinand_table` describes `F35SQA002G`, `F35SQA001G`, and `F35SQB002G` with `SPINAND_HAS_QE_BIT`, geometry, ECC requirements, and ECC info.
- `foresee_spinand_manufacturer` exports the descriptor used by the core.

## Control Flow

On probe, `core.c` matches the Foresee manufacturer ID and initializes the chip from the table. Operation variants are filtered through SPI MEM controller capabilities. On read completion, the selected ECC callback returns corrected-bit counts or uncorrectable errors for MTD accounting.

## Dependencies

The file depends on `<linux/mtd/spinand.h>`, MTD OOB layout structures, and the core's standard register/status read flow. It has no standalone module lifecycle; all entry occurs through `core.c`.

## Integration Points

The manufacturer descriptor is linked into the monolithic SPI-NAND object and listed in the core manufacturer array. OOB layout and ECC callbacks are integrated through `SPINAND_ECCINFO`.

## Risks

Foresee parts in this file use similar operation variants but different ECC strengths and status decoders. A wrong decoder can cause false `-EBADMSG` or understated bitflip counts. The shared OOB layout must remain compatible with both 64-byte and 128-byte OOB geometries.

## Test/Build Signals

Build signal is clean compilation of `foresee.o`. Runtime signals include successful detection of each supported ID, correct quad-enable behavior, plausible OOB free-byte count, and ECC statistics matching injected or observed bitflip conditions.
