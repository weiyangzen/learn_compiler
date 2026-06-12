# Research: sources/linux/drivers/firmware/google/vpd_decode.c

## Purpose
Implements parsing for Google VPD encoded key/value entries.

## Important APIs/data structures
`vpd_decode_string()` is the exported parser. Helpers decode variable-length 7-bit lengths and extract bounded key/value slices.

## Control flow
Starting at `*consumed`, the parser reads an entry type. For info or string entries it decodes key and value lengths, bounds-checks both, advances the consumed cursor, and invokes the callback only for string entries.

## Dependencies
Uses local constants and callback typedef from `vpd_decode.h`.

## Integration points
Used by `vpd.c` to turn RO/RW VPD blobs into sysfs key attributes.

## Risks
All lengths are firmware-controlled. The code checks maximum remaining bytes before exposing pointers, but callers must handle parser failure and callback errors appropriately.

## Test/build signals
Built as part of `vpd-sysfs`. Unit-style coverage should include multi-byte lengths, truncated entries, info entries, string entries, and invalid type terminators.
