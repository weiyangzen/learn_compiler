# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_overdriver.c

## Purpose

`pp_overdriver.c` provides a built-in Vega10 default fuse lookup table for PowerPlay overdrive/AVFS calibration use. The file has one exported lookup routine, `pp_override_get_default_fuse_value()`, which maps a 64-bit fuse key to a fixed set of VFT coefficients.

## Important APIs/Data Structures

- `vega10_fuses_default[]`: static constant array of `struct phm_fuses_default` entries. Each entry stores `key` plus VFT2, VFT1, and VFT0 coefficient triplets: `m1`, `m2`, and `b`.
- Sentinel entry: the table ends with an entry whose `key` is `0`.
- `pp_override_get_default_fuse_value(uint64_t key, struct phm_fuses_default *result)`: scans the static table and copies the matching record into `result`.

## Control Flow

The lookup starts at the first `vega10_fuses_default` entry and increments until it reaches the zero-key sentinel. On a key match it copies every field from the matched entry into the caller-provided `result` structure and returns `0`. If no key matches before the sentinel, it returns `-EINVAL`.

There is no allocation, caching, or hardware access in this file. Its behavior is deterministic for a given `key`.

## Dependencies

- Includes `pp_overdriver.h` for `struct phm_fuses_default` and the exported prototype.
- Includes `<linux/errno.h>` for `-EINVAL`.
- Depends on Linux fixed-width integer types through the header.

## Integration Points

The file is intended to be linked into the AMD PowerPlay hardware manager code. Other code can call `pp_override_get_default_fuse_value()` when it has a fuse key and needs default VFT values without reading or computing them from firmware. The data shape matches the declaration in `pp_overdriver.h`.

## Risks

- The function does not validate `result`; a null pointer would be dereferenced on a successful match.
- Lookup is linear across a large static table. This is acceptable for infrequent calibration lookup, but it is not optimized for hot paths.
- The static table is Vega10-specific by naming and content. Reusing it for other ASICs would silently return incorrect defaults if keys overlap or if callers assume broader coverage.
- The zero-key sentinel means key `0` cannot be represented as a valid lookup entry.

## Test/Build Signals

- Compile-time coverage should catch mismatches between the table initializer and `struct phm_fuses_default`.
- Unit-style validation can exercise a known key returning `0`, an unknown key returning `-EINVAL`, and confirm all copied fields match the table entry.
- Kernel build signals should include successful compilation of this translation unit and any AMDGPU PowerPlay object that references `pp_override_get_default_fuse_value()`.
