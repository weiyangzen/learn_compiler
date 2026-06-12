# Research: sources/linux/drivers/mtd/tests/oobtest.c

## Purpose
This destructive NAND module tests out-of-band read/write behavior across whole-device OOB writes, block-size OOB reads, varying offsets/lengths, bounds failures, and OOB access across block boundaries.

## Important APIs/data structures
Module parameters are `dev` and `bitflip_limit`. Globals track MTD geometry, read/write buffers, bad-block table, current OOB offset/length, error count, and deterministic PRNG state. Key helpers are `write_eraseblock()`, `write_whole_device()`, `verify_eraseblock()`, `verify_eraseblock_in_one_go()`, `verify_all_eraseblocks()`, `memcmpshowoffset()`, and `memffshow()`.

## Control flow
Module init requires a valid NAND MTD device, allocates buffers and BBT, scans bad blocks, then runs five tests. It erases good blocks, writes deterministic OOB data, verifies per-page or whole-block OOB reads, varies OOB offsets/lengths, intentionally attempts out-of-bounds OOB/device accesses expecting errors, and finally verifies two-page OOB transfers spanning eraseblock boundaries.

## Dependencies
The module depends on `mtd_read_oob()`, `mtd_write_oob()`, `MTD_OPS_AUTO_OOB`, bad-block scanning and erase helpers from `mtd_test.c`, and kernel PRNG state.

## Integration points
It is built as `mtd_oobtest` and validates NAND driver OOB layout handling through public MTD APIs. It uses module init return code and logs as the test result interface.

## Risks
The module warns that it wipes all data on the selected MTD device. Bitflips up to `bitflip_limit` are tolerated, which can hide marginal media behavior if configured too high. The test assumes `mtd->oobavail` is meaningful and that AUTO_OOB layout is supported.

## Test/build signals
Success prints all five test phases and `finished with 0 errors`. Expected negative checks log that errors occurred as expected. Build requires MTD tests and NAND-capable MTD APIs.
