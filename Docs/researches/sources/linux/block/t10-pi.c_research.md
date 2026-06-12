# Research: sources/linux/block/t10-pi.c

## Purpose
Implements generation, verification, and reference-tag remapping for T10 protection information (PI) and related integrity metadata in the Linux block layer.

## Important APIs/Data Structures
- Public helpers: `bio_integrity_generate()`, `bio_integrity_verify()`, `blk_integrity_prepare()`, `blk_integrity_complete()`.
- Iteration engine: `blk_integrity_iterate()`, `blk_integrity_interval()`.
- Integrity state: `struct blk_integrity_iter`.
- PI tuple handling: `union pi_tuple`, `blk_integrity_copy_to_tuple()`, `blk_integrity_copy_from_tuple()`, `blk_tuple_remap_begin()/end()`.
- Verification/setters for the supported checksum types: CRC64, T10 DIF CRC16, and IP checksum.

## Control Flow
For generation or verification, the code fetches the disk’s `blk_integrity` profile and initializes a `blk_integrity_iter` from the bio’s data and protection vectors. `blk_integrity_iterate()` walks each data segment, accumulating the configured checksum over protection intervals. When an interval boundary is reached, `blk_integrity_interval()` computes any metadata-prefix checksum contribution, maps or copies the PI tuple from the protection vector, and either verifies the stored guard/reference/application tags or writes freshly generated tags back. Separate prepare/complete paths remap reference tags between virtual bio seeds and request-level on-disk tags using `blk_integrity_remap()` and the per-format tuple mutators.

## Dependencies
- Block integrity core: `linux/blk-integrity.h`, `linux/t10-pi.h`, internal `"blk.h"`.
- Checksum implementations: `crc-t10dif`, `crc64`, and networking checksum helpers.
- BIO iteration and kmap helpers for scatter-gather metadata access.

## Integration Points
- Called by the block layer around I/O submission and completion for devices that advertise integrity profiles.
- Uses `blk_get_integrity()` and `bio_integrity()` metadata state embedded in bios and requests.
- Reports integrity failures through `BLK_STS_PROTECTION` and `pr_err()` diagnostics tied to the backing disk name.

## Risks
- The code assumes `blk_validate_integrity_limits()` has already guaranteed tuple-size compatibility with `union pi_tuple`.
- Reference-tag escape handling is format-specific; a mismatch in device expectations can produce false protection failures.
- Protection metadata that spans segments forces temporary on-stack tuple copies, which is correct but easy to regress if tuple-size assumptions change.

## Test/Build Signals
- Build depends on enabled checksum implementations and block integrity support.
- Good tests should cover CRC64, CRC16, and IP modes; front-padding (`pi_offset`) cases; remap prepare/complete symmetry; and escaped application/reference tags.
- Integrity failures are surfaced via explicit kernel error messages with sector/tag details.
