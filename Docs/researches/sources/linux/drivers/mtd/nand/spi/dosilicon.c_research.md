# Research: sources/linux/drivers/mtd/nand/spi/dosilicon.c

## Purpose

This file provides Dosilicon SPI-NAND chip descriptions for the generic SPI-NAND framework. It supports `DS35Q1GA` and `DS35M1GA` devices with a shared OOB layout and operation variants.

## Important APIs/Data Structures

- Shared `read_cache_variants`, `write_cache_variants`, and `update_cache_variants` cover x1, dual, and quad cache operations.
- `ds35xx_ooblayout` describes ECC and free OOB regions.
- `dosilicon_spinand_table` contains two 1-Gbit-class entries with opcode-dummy READ ID, 2 KiB pages, 64-byte OOB, 4-bit/512 ECC requirements, and `SPINAND_HAS_QE_BIT`.
- `dosilicon_spinand_manufacturer` exports the manufacturer descriptor.

## Control Flow

The core matches the Dosilicon manufacturer ID, compares the device ID against `dosilicon_spinand_table`, copies geometry and ECC metadata into `struct spinand_device`, and selects compatible cache operations. At runtime all page I/O is handled by `core.c`; this file contributes only the OOB layout and static chip metadata.

## Dependencies

The file depends on SPI-NAND core macros and MTD OOB layout structures. It relies on the core's generic ECC status decoding and quad-enable handling.

## Integration Points

The manufacturer descriptor is linked by the SPI-NAND Makefile and referenced by the core manufacturer list. Its `SPINAND_ECCINFO` OOB layout becomes the MTD OOB layout when on-die ECC is initialized.

## Risks

Both supported chips share one OOB layout and generic ECC decoding; either assumption must match the datasheet. Because quad variants are listed and `SPINAND_HAS_QE_BIT` is set, controllers that support quad commands will depend on successful QE-bit programming.

## Test/Build Signals

Build signal is clean compilation of `dosilicon.o` into `spinand.o`. Runtime signals are detecting `DS35Q1GA` or `DS35M1GA`, reporting expected page/OOB geometry, exposing correct OOB free bytes, and passing basic MTD erase/read/write tests with ECC enabled.
