# Research: sources/linux/drivers/mtd/tests/pagetest.c

## Purpose
This destructive NAND module tests page read/write correctness, read isolation across internal data buffers, erase behavior, and eraseblock boundary reads.

## Important APIs/data structures
The module parameter is `dev`. Globals include `mtd`, `twopages`, `writebuf`, `boundary`, `bbt`, page/eraseblock counts, and deterministic PRNG state. Important helpers are `write_eraseblock()`, `verify_eraseblock()`, `crosstest()`, `erasecrosstest()`, and `erasetest()`.

## Control flow
Module init validates a NAND device, allocates buffers, scans bad blocks, erases good blocks, writes deterministic data to all good eraseblocks, and verifies two-page reads across each block. It then performs a crosstest reading far-apart pages to catch dataRAM contamination, an erase cross-test involving first/last good blocks, and a final erase test confirming erased pages read as `0xff`.

## Dependencies
It depends on MTD read/write/erase helpers from `mtd_test.c`, bad-block support, NAND geometry fields, and `prandom` deterministic data generation.

## Integration points
Built as `mtd_pagetest`, it exercises the selected NAND driver through public MTD APIs and reports via kernel logs and module init return value.

## Risks
The test erases and writes the whole selected device. It assumes page size equals `mtd->writesize` and skips non-NAND devices. Verification uses deterministic PRNG replay, so any accidental change in seed order breaks comparisons.

## Test/build signals
Success logs whole-device erase/write/verify progress, `crosstest ok`, `erasecrosstest ok` when applicable, `erasetest ok`, and `finished with 0 errors`. Failures print address-specific verify messages and return an error.
