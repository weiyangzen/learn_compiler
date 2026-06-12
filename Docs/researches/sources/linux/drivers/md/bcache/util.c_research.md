# Research: sources/linux/drivers/md/bcache/util.c

## Purpose
`util.c` implements shared bcache utility routines for human-readable numeric parsing/formatting, UUID parsing, zero checks, time statistics, rate limiting, and direct bio vector setup/allocation.

## Important APIs/data structures
The file defines `bch_strtoint_h()`, `bch_strtouint_h()`, `bch_strtoll_h()`, and `bch_strtoull_h()` through the `STRTO_H` macro, plus `bch_hprint()`, `bch_is_zero()`, `bch_parse_uuid()`, `bch_time_stats_update()`, `bch_next_delay()`, `bch_bio_map()`, and `bch_bio_alloc_pages()`.

Important data structures are `struct time_stats`, `struct bch_ratelimit`, `struct bio`, and `struct bio_vec`, with most structure declarations coming from `util.h` and kernel block headers.

## Control flow
The human-number parser reads a base-10 signed or unsigned value, accepts suffixes from `k` through larger binary units, validates trailing newline/NUL and overflow, then multiplies by powers of 1024. `bch_hprint()` performs the inverse display operation by scaling a signed 64-bit value down to a compact unit string.

`bch_parse_uuid()` scans hexadecimal UUID text, ignoring separators such as `-` and `:`, and fills a 16-byte binary UUID nibble by nibble. `bch_time_stats_update()` locks the stats object, computes duration and frequency from `local_clock()`, updates max duration and EWMA fields, then records the latest timestamp. `bch_next_delay()` advances a ratelimit schedule by work done and clamps schedule drift before returning a jiffy delay.

`bch_bio_map()` directly populates an empty bio's vector table for a contiguous kernel or vmalloc buffer, or leaves pages unset when `base` is `NULL`. `bch_bio_alloc_pages()` allocates one page per existing bio vector and rolls back on failure.

## Dependencies
The file depends on `util.h` plus kernel bio, block, ctype, debugfs, module, seq_file, types, vmalloc, and local clock APIs. It uses `simple_strtol`-style parsing, `tolower()`, `is_vmalloc_addr()`, `vmalloc_to_page()`, `virt_to_page()`, `alloc_page()`, `__free_page()`, and kernel time comparison helpers.

## Integration points
`sysfs.h` and `sysfs.c` use the human parse/print helpers for bcache sysfs values. `super.c` uses zero and UUID helpers for superblock validation and attach parsing. `writeback.c`, metadata I/O, UUID I/O, and priority I/O use `bch_bio_map()` and page allocation helpers for bios. Time stats feed sysfs time-stat attributes exposed for btree and sort operations.

## Risks
The numeric parser uses legacy simple string conversion and must defend overflow itself; suffix handling must stay compatible with sysfs expectations. `bch_hprint()` assumes a sufficiently sized buffer. `bch_bio_map()` directly manipulates bio internals and assumes the bio vector table is empty and large enough for the requested size. Page allocation rollback in `bch_bio_alloc_pages()` depends on correctly initialized `bi_vcnt`.

## Test/build signals
Build coverage confirms macro-generated parsers match declarations in `util.h`. Runtime signals include correct sysfs parsing of values such as `4M` and `30G`, correct UUID parsing for attach, stable time-stat output, and successful metadata/writeback bios that use mapped buffers. Fault tests should cover overflow suffix parsing, malformed UUIDs, vmalloc-backed bio mapping, and page allocation failure rollback.
