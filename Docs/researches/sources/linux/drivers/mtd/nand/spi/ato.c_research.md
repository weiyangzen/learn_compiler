# Research: sources/linux/drivers/mtd/nand/spi/ato.c

## Purpose

This file adds ATO SPI-NAND support to the generic SPI-NAND framework. It is a compact manufacturer table for the `ATO25D1GA` part with its cache operations and OOB layout.

## Important APIs/Data Structures

- `read_cache_variants`, `write_cache_variants`, and `update_cache_variants` describe supported x1/x2/x4 cache read and program-load operations.
- `ato25d1ga_ooblayout` defines ECC bytes and free bytes in the 64-byte OOB area.
- `ato_spinand_table` describes `ATO25D1GA` with opcode-address read ID, 2 KiB pages, 64-byte OOB, 1-bit-per-512-byte ECC requirement, and `SPINAND_HAS_QE_BIT`.
- `ato_spinand_manufacturer` exports manufacturer ID `0x9b`.

## Control Flow

The SPI-NAND core reads the ID, matches manufacturer `0x9b`, and initializes the device from `ato_spinand_table`. The core then chooses supported operation variants, enables quad mode if needed, installs the OOB layout for on-die ECC, and uses the common status decoding because this file does not provide a custom ECC callback.

## Dependencies

The file depends on SPI-NAND core macros in `<linux/mtd/spinand.h>` and the MTD OOB layout API. It relies on `core.c` for probing, cache I/O, status polling, ECC enable/disable, and MTD registration.

## Integration Points

The exported manufacturer descriptor is linked into `spinand.o` and included in `core.c`'s manufacturer scan list. The chip table integrates with `spinand_match_and_init()` through standard `SPINAND_INFO` metadata.

## Risks

The lack of custom ECC decoding assumes the standard `STATUS_ECC_*` bits map correctly for the part. OOB layout mistakes would affect bad-block marker preservation and filesystem metadata. If a controller cannot support any listed cache variant, the part will be rejected even if a slower command could theoretically work.

## Test/Build Signals

Build signal is successful inclusion in `spinand.o`. Runtime signals include `ATO25D1GA` being detected, `mtd->oobavail` matching the free OOB layout, successful raw and ECC-protected page reads, and quad operations only being selected on controllers that support them.
