# Research: sources/linux/include/linux/mtd/bbm.h

## Purpose
`mtd/bbm.h` defines bad-block table descriptors and bad-block management hooks for NAND and OneNAND MTD devices.

## Important APIs/Data Structures
It defines `NAND_MAX_CHIPS`, `struct nand_bbt_descr`, NAND BBT option flags for bits-per-block, location, per-chip tables, versioning, creation/write policy, OOB use, dynamic descriptors, scan limits, OneNAND read error flags, `struct bbm_info` with bad-block callbacks and descriptor pointers, and `onenand_default_bbt()`.

## Control Flow
NAND/OneNAND code scans flash for bad-block markers or existing BBT patterns, creates/updates tables according to descriptor flags, uses callback hooks to test, mark, and reserve blocks, and may store table metadata in flash or memory.

## Dependencies
It depends on MTD core types such as `struct mtd_info` and NAND/OneNAND implementation callbacks supplied by including code.

## Integration Points
Used by raw NAND, OneNAND, and MTD bad-block management code during probe, erase/write protection, and bad-block marking.

## Risks
Wrong descriptor flags can overwrite OOB data, miss factory bad blocks, or fail to persist newly bad blocks. Per-chip versus whole-device table handling matters for multi-chip packages.

## Test/Build Signals
Build signals include NAND/OneNAND MTD compilation. Runtime signals include BBT scan/create/write, bad-block marking, OOB/no-OOB variants, and multi-chip bad-block tests.
