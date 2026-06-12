# Research: sources/linux/include/linux/t10-pi.h

## Purpose
Defines T10 Protection Information tuple formats and helpers for deriving protection reference tags from block requests.

## Important APIs/Data Structures
`enum t10_dif_type` identifies protection types 0 through 3. `struct t10_pi_tuple` stores guard, application, and 32-bit reference tags. `struct crc64_pi_tuple` stores a 64-bit guard and 48-bit reference tag. Helpers include `full_pi_ref_tag()`, `t10_pi_ref_tag()`, `lower_48_bits()`, and `ext_pi_ref_tag()`. Escape constants define application and reference tag sentinel values.

## Control Flow
Callers derive a logical block reference from request position and queue block size. If block integrity interval exponent is available, it overrides the normal logical block-size shift. Narrow helpers then truncate the full reference to 32 or 48 bits.

## Dependencies
The header depends on block multiqueue request types, queue limits, sector size constants, endian types, and `ilog2()`.

## Integration Points
Block integrity, SCSI, storage targets, and DIF/DIX-capable drivers use these tuple declarations to prepare or validate protection metadata.

## Risks
Incorrect shift selection corrupts reference tags. Truncation to 32 or 48 bits must match the protection format. The helper conditionally observes `CONFIG_BLK_DEV_INTEGRITY`, so build configuration can change tag derivation.

## Test/Build Signals
Build storage configurations with and without block integrity. Tests should validate reference tags for different logical block sizes, integrity intervals, and boundary values near 32-bit and 48-bit truncation.
