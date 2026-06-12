# Research: sources/linux/drivers/mtd/tests/subpagetest.c

## Purpose
This destructive NAND module tests subpage write/read behavior, variable multiples of subpage writes, and erased-state verification.

## Important APIs/data structures
The module parameter is `dev`. Globals include MTD geometry, `subpgsize`, `bufsize`, read/write buffers, BBT, error count, and PRNG state. Helpers write and verify two single subpages, write and verify increasing multiples from 1 to 32 subpages, print failing subpage data, and verify erased `0xff` content.

## Control flow
Module init opens a NAND device, computes `subpgsize = writesize >> subpage_sft`, allocates buffers, scans bad blocks, erases good blocks, writes two subpages per eraseblock with seed 1, verifies them, erases and verifies all `0xff`, writes variable-length subpage chunks with seed 3, verifies them, then erases and verifies `0xff` again.

## Dependencies
It depends on NAND MTD geometry, direct `mtd_read()`/`mtd_write()` calls, shared erase and bad-block helpers, and deterministic PRNG replay.

## Integration points
Built as `mtd_subpagetest`, it validates NAND subpage support through the public MTD interface and reports failures through logs and init return code.

## Risks
The module wipes the device. It assumes the driver supports subpage writes of the derived size and aligned multiples. Corrected bitflips are tolerated when full requested data length is returned.

## Test/build signals
Success logs write/verify passes and `finished with 0 errors`. Failures show addresses, expected/written data for small subpage mismatches, and returned MTD errors.
