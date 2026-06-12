# Research: sources/linux/drivers/mtd/nand/onenand/onenand_bbt.c

## Purpose

`onenand_bbt.c` provides the memory-resident bad-block table implementation for OneNAND devices. It scans factory bad-block markers from OOB, builds a 2-bit-per-block table, exposes lookup through `bbm_info`, and installs the default OneNAND BBT support used by the generic core.

## Important APIs/Data Structures

The public entry point is `onenand_default_bbt(struct mtd_info *mtd)`. Internal helpers include `check_short_pattern()`, `create_bbt()`, `onenand_memory_bbt()`, `onenand_isbad_bbt()`, and `onenand_scan_bbt()`. The important data structures are `struct onenand_chip`, `struct bbm_info`, `struct nand_bbt_descr`, `struct mtd_oob_ops`, and the allocated `bbm->bbt` byte array. `largepage_memorybased` describes the default two-byte `0xff, 0xff` good-block pattern at OOB offset zero.

## Control Flow

`onenand_default_bbt()` allocates `struct bbm_info`, selects the default marker descriptor if the platform did not provide one, and calls `onenand_scan_bbt()`. Scanning allocates enough memory for two bits per eraseblock, stores the erase shift in `bbm->bbt_erase_shift`, installs `onenand_isbad_bbt()` as the lookup hook when absent, and calls `create_bbt()`. `create_bbt()` iterates eraseblocks, reads the first marker bytes from OOB through `onenand_bbt_read_oob()`, treats fatal read errors as scan failures, marks blocks as initially bad when reads fail or the pattern does not match, and advances by Flex-OneNAND erase regions when necessary.

## Dependencies

The file depends on MTD and OneNAND headers, `struct nand_bbt_descr` definitions, heap allocation, and the OneNAND core helper `onenand_bbt_read_oob()`. Flex-OneNAND-aware iteration depends on `FLEXONENAND()` and `flexonenand_region()` from the OneNAND support layer.

## Integration Points

`onenand_base.c` sets `this->scan_bbt` to `onenand_default_bbt()` when controller glue does not override it. `onenand_block_isbad_nolock()` later consults `bbm->isbad_bbt()` to answer MTD bad-block queries. `onenand_release()` owns teardown of `bbm->bbt` and `this->bbm`.

## Risks

The scan only reads a short marker pattern and does not maintain on-flash mirrored BBT metadata, so bad-block state is rebuilt at probe and must be updated in RAM by mark-bad paths. The allocation length depends on `chipsize` and erase shift being initialized correctly. `create_bbt()` treats nonfatal marker-read problems as initial bad blocks, which is conservative but can reduce available flash if the lower read path reports recoverable issues unexpectedly. Flex-OneNAND region advancement must match the active boundary layout or scan offsets drift.

## Test/Build Signals

Build signals are symbol resolution for `onenand_default_bbt()` and OneNAND core references. Runtime signals include the "Scanning device for bad blocks" log, accurate `mtd->ecc_stats.badblocks`, stable `block_isbad` answers, successful mark-bad updates in the in-memory table, and no probe failure from fatal OOB reads or BBT allocation errors.
