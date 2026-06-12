# Research: sources/linux/drivers/mtd/tests/mtd_test.c

## Purpose
This file provides shared helper functions for MTD test modules. It centralizes erase, bad-block scanning, good-block erasure, read, and write wrappers with consistent logging and length checks.

## Important APIs/data structures
Exported GPL symbols are `mtdtest_erase_eraseblock()`, `mtdtest_scan_for_bad_eraseblocks()`, `mtdtest_erase_good_eraseblocks()`, `mtdtest_read()`, and `mtdtest_write()`. The helpers operate on `struct mtd_info`, eraseblock numbers, bad-block tables, offsets, and caller-provided buffers.

## Control flow
Erase builds an `erase_info` and calls `mtd_erase()`. Bad-block scanning skips devices that cannot have bad blocks, otherwise fills the caller's `bbt`. Good-block erasure walks a range and erases entries not marked bad. Read and write call the MTD core, verify full transfer length, and normalize corrected bitflips to success for reads.

## Dependencies
The file depends on MTD core APIs, scheduler rescheduling, module export support, and declarations from `mtd_test.h`.

## Integration points
Most test modules include `mtd_test.h` and link against this helper object through the tests Makefile. The exported symbols are available to separate test modules loaded into the kernel.

## Risks
The helpers are intentionally simple and do not preserve data; callers must ensure target devices are disposable. `mtdtest_read()` hides corrected ECC bitflips by design, which is appropriate for most tests but not for tests measuring bitflip counts.

## Test/build signals
Successful builds export the helper symbols. Runtime signals are consistent error logs such as erase failure, read failure, or write failure; callers propagate returned errno values from module init paths.
