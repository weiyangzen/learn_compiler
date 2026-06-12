# Research: sources/linux/drivers/mtd/tests/readtest.c

## Purpose
This module performs a read-only page-by-page sweep of an MTD device and optionally reads each page's OOB area. It is intended to detect read path and OOB read failures without erasing or writing.

## Important APIs/data structures
The only module parameter is `dev`. Globals include `mtd`, page data buffer `iobuf`, OOB buffer `iobuf1`, bad-block table, page size, eraseblock count, and pages per eraseblock. Helpers include `read_eraseblock_by_page()` and `dump_eraseblock()`.

## Control flow
Module init opens the selected MTD device, chooses a page size of 512 for byte-write devices or `mtd->writesize` otherwise, allocates buffers, scans bad blocks, and reads every good eraseblock one page at a time. On read errors it dumps page data and OOB bytes from the failing eraseblock.

## Dependencies
It depends on MTD core reads, OOB reads in `MTD_OPS_PLACE_OOB`, shared bad-block scanning and read helpers, and scheduler rescheduling.

## Integration points
Built as `mtd_readtest`, it can be loaded against MTD devices to validate non-destructive read behavior. It shares helper code with the destructive tests but does not erase or write.

## Risks
OOB buffer allocation uses `mtd->erasesize`, which assumes total OOB bytes per eraseblock fit that size. Corrected bitflips in normal page reads are ignored by `mtdtest_read()`, but raw OOB reads only tolerate `mtd_is_bitflip()` explicitly.

## Test/build signals
Success prints `finished`. Failures log read/OOB failure addresses, dump eraseblock contents, print `finished with errors`, and return the first error.
