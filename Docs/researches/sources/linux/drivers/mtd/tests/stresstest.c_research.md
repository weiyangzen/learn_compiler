# Research: sources/linux/drivers/mtd/tests/stresstest.c

## Purpose
This destructive module performs random read and write operations across an MTD device to stress erase/write sequencing and boundary handling.

## Important APIs/data structures
Module parameters are `dev` and `count`. Globals include MTD geometry, `readbuf`, `writebuf`, bad-block table, and per-eraseblock write offsets. Random helpers choose eraseblocks, offsets, lengths, and read/write operation type.

## Control flow
Module init opens the device, computes geometry, requires at least two eraseblocks, allocates two-eraseblock buffers and offset tracking, fills write data, scans bad blocks, and performs `count` random operations. Writes erase blocks when their tracked offset reaches the end, may span into the next eraseblock if it is good, and update offsets accordingly. Reads avoid crossing into a bad following block.

## Dependencies
It depends on MTD read/write/erase helpers, bad-block scanning, random number generation, `vmalloc()` for large buffers, and signal-aware relaxation.

## Integration points
Built as `mtd_stresstest`, it exercises generic MTD APIs and device-specific drivers under mixed random workloads.

## Risks
The test wipes data and does not verify read data against a model, so it stresses API robustness more than data correctness. `rand_len()` can return zero, producing zero-length operations depending on offset. The write model assumes page-rounded writes and erase-before-write discipline through per-block offsets.

## Test/build signals
Success prints progress every 1024 operations and `finished, <count> operations done`. Failures log helper-level MTD errors and return the errno.
