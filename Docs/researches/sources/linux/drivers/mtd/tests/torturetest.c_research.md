# Research: sources/linux/drivers/mtd/tests/torturetest.c

## Purpose
This destructive module repeatedly erases and writes selected eraseblocks to stress flash endurance and data retention. It is intentionally dangerous and can wear out flash.

## Important APIs/data structures
Module parameters are `dev`, `eb`, `ebcnt`, `pgcnt`, `gran`, `check`, and `cycles_count`. Buffers hold alternating `0x55/0xaa` patterns, all-`0xff`, and readback data. Helpers include `check_eraseblock()`, `write_pattern()`, `report_corrupt()`, `print_bufs()`, and `countdiffs()`.

## Control flow
Module init validates parameters, allocates pattern buffers, builds patterns per page, scans bad blocks in the selected range, and loops until `cycles_count` reaches zero or indefinitely by default. Each cycle erases good blocks, optionally verifies erased `0xff`, writes alternating patterns, optionally verifies written data with retries, increments the cycle count, and periodically logs elapsed time.

## Dependencies
It depends on MTD read/write/erase APIs, shared bad-block scanning and erase helpers, kernel timing, and signal-aware relaxation.

## Integration points
Built as `mtd_torturetest`, it is a manual stress tool for selected MTD ranges rather than a normal automated test. It reports detailed corruption diffs to kernel logs.

## Risks
The file explicitly warns it may kill flash. Infinite default cycles are risky unless the user supplies `cycles_count`. Partial-page torture through `pgcnt` changes offsets to the end of each eraseblock, so parameter validation is important.

## Test/build signals
Success for bounded runs logs `finished after <n> erase cycles`. Verification failures print page/byte/bit differences and return an error. Progress appears every `gran` erase cycles.
