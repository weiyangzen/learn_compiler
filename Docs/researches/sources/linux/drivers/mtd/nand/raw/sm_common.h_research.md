# Research: sources/linux/drivers/mtd/nand/raw/sm_common.h

## Purpose

`sm_common.h` declares the SmartMedia/xD shared OOB format, media geometry constants, validation helpers, and the registration API implemented by `sm_common.c`.

## Important APIs/Data Structures

- `struct sm_oob` models the 16-byte SmartMedia OOB sector as reserved bytes, data status, block status, two LBA copies, and two 3-byte ECC fields. It is packed to match on-flash layout.
- `SM_SECTOR_SIZE`, `SM_OOB_SIZE`, `SM_MAX_ZONE_SIZE`, `SM_SMALL_PAGE`, and `SM_SMALL_OOB_SIZE` encode SmartMedia/xD geometry assumptions.
- `sm_register_device(struct mtd_info *mtd, int smartmedia)` registers an already wired NAND chip as SmartMedia or xD media.
- `sm_sector_valid()` treats a sector as valid when at least five bits are set in `data_status`.
- `sm_block_valid()` treats a block as valid when at least seven bits are set in `block_status`.
- `sm_block_erased()` recognizes an all-`0xff` `struct sm_oob`.

## Control Flow

This header has no standalone execution path. Its inline helpers are intended for SmartMedia/xD format consumers that parse OOB metadata. The validation helpers use bit-weight thresholds instead of exact byte equality, matching the media format's status-byte tolerance.

## Dependencies

- `linux/bitops.h` for `hweight16()`.
- `linux/mtd/mtd.h` for `struct mtd_info`.
- Standard `memcmp()` availability through kernel headers included by users.

## Integration Points

- `sm_common.c` consumes the geometry constants and `struct sm_oob` for OOB layout and bad-block marking.
- Flash translation or card-reader code can use the inline helpers to distinguish valid, invalid, and erased SmartMedia OOB sectors.
- The exported registration declaration is the boundary between low-level NAND bus drivers and SmartMedia/xD media handling.

## Risks

- The helpers assume the caller provides a full 16-byte SmartMedia OOB object; applying them to partial OOB buffers can misclassify media state.
- `sm_block_erased()` compares the full packed structure against four 32-bit erased words, so changes to packing or size would break the erased check.
- The constants describe SmartMedia/xD conventions, not generic NAND geometry.

## Test/Build Signals

- Header build coverage comes from `sm_common.c` and any SmartMedia/xD users.
- Useful tests should check bit-count threshold behavior, all-`0xff` erased detection, and packed structure size/layout assumptions.
- No runtime logs originate from this header.
