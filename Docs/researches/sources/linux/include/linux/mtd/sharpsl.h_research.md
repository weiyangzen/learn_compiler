# Research: sources/linux/include/linux/mtd/sharpsl.h

## Purpose
Defines platform data for Sharp SL NAND devices.

## Important APIs/data structures
`struct sharpsl_nand_platform_data` stores a bad-block pattern pointer and an initialization callback receiving the platform device and NAND chip.

Local declaration scan: 1 macros, 3 struct declarations, 0 enum declarations. Notable declarations include structs `sharpsl_nand_platform_data`, `nand_bbt_descr`, `mtd_partition`.

## Control flow
Board/platform code supplies this data; the Sharp SL NAND driver applies the custom bad-block scan pattern and calls the init hook during probe before completing NAND registration.

## Dependencies
Forward declares `struct nand_bbt_descr`, `struct nand_chip`, and `struct platform_device` from raw NAND/platform contexts. Direct include scan: `<linux/mtd/rawnand.h>`, `<linux/mtd/partitions.h>`.

## Integration points
Legacy board-specific customization layer for Sharp SL devices using raw NAND MTD.

## Risks
Custom bad-block patterns must match the factory layout. The init callback can mutate chip configuration, so ordering relative to scan/ECC setup matters.

## Test/build signals
Build signal is Sharp SL NAND support. Runtime signals include expected bad-block scan results and successful board-specific initialization.
