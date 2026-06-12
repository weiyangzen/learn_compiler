# Research: sources/linux/drivers/mtd/tests/speedtest.c

## Purpose
This destructive module measures MTD erase, write, and read throughput using eraseblock, single-page, two-page, and multi-block erase access patterns.

## Important APIs/data structures
Module parameters are `dev` and `count`. Globals track MTD geometry, a random I/O buffer, bad-block table, good eraseblock count, and timing points. Helpers implement eraseblock/page/two-page read/write and `multiblock_erase()`. `calc_speed()` reports KiB/s from elapsed time and good eraseblock capacity.

## Control flow
Module init opens the device, derives page and eraseblock counts, optionally limits the number of eraseblocks, allocates a buffer and BBT, erases good blocks, and times a sequence of write/read/erase tests. Multi-block erase loops test block group sizes from 2 through 64 where contiguous good blocks permit.

## Dependencies
It depends on MTD core erase, shared `mtd_test` read/write/erase helpers, kernel timing APIs, random data generation, and bad-block scanning.

## Integration points
Built as `mtd_speedtest`, it is a benchmark module for any selected MTD device, though it treats byte-write devices as having a 512-byte page for test granularity.

## Risks
It wipes data on the selected device. Throughput is computed over all good eraseblock capacity, so skipped bad blocks and partial multi-block groups can skew comparisons. The benchmark is synchronous and kernel-log based, so system load affects results.

## Test/build signals
Success logs speeds for eraseblock write/read, page write/read, two-page write/read, erase, and multi-block erase. Failures return MTD errno and log the failing operation.
