# Research: sources/linux/drivers/mtd/tests/nandbiterrs.c

## Purpose
This module tests NAND ECC recovery by creating bit errors on a selected page. It supports incremental artificial bit clearing and repeated overwrite stress to observe ECC correction limits.

## Important APIs/data structures
Module parameters are `dev`, `page_offset`, `seed`, and `mode`. Global state tracks `offset`, `eraseblock`, `subsize`, `subcount`, the selected `mtd_info`, and one-page read/write buffers. Helpers include `hash()`, `write_page()`, `rewrite_page()`, `read_page()`, `verify_page()`, `insert_biterror()`, `incremental_errors_test()`, and `overwrite_test()`.

## Control flow
Module init opens the MTD device, requires NAND, computes subpage layout and target page offset, allocates buffers, erases the containing block, and dispatches mode 0 or mode 1. Incremental mode writes deterministic data, rewrites raw data while adding one `1 -> 0` bit per subpage each round, reads through ECC, and verifies until ECC reports failure. Overwrite mode repeatedly writes the same data and records a corrected-bit histogram.

## Dependencies
The module depends on NAND MTD behavior, raw OOB writes for ECC-bypassing rewrites, ECC stats, and shared `mtd_test` helpers. It uses `mtd_write_oob()` in `MTD_OPS_RAW` mode and normal `mtd_read()` for ECC-observed reads.

## Integration points
Built as `mtd_nandbiterrs`, it is loaded by users with a specific MTD device and page. It exercises the selected NAND controller/driver ECC path rather than only software helper code.

## Risks
The test erases the containing block and writes the selected page, so it is destructive to that eraseblock. It assumes injected errors can be made by clearing bits and that subpage ECC granularity matches `writesize >> subpage_sft`. The success path sets `err = -EIO` after printing finished successfully, which is an odd module-init return behavior worth treating carefully.

## Test/build signals
Runtime success is indicated by logs showing correction up to a limit, expected read error when ECC capacity is exceeded, or an overwrite histogram. Failures include read/write/OOB errors, verify mismatches despite read success, and invalid non-NAND targets.
