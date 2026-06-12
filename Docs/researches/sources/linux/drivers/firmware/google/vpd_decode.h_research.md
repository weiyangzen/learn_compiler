# Research: sources/linux/drivers/firmware/google/vpd_decode.h

## Purpose
Declares Google VPD decoder result codes, entry types, callback signature, and parser entry point.

## Important APIs/data structures
Defines `VPD_OK`, `VPD_FAIL`, type constants for terminator, string, info, and implicit terminator, `vpd_decode_callback`, and `vpd_decode_string()`.

## Control flow
No executable flow. The callback contract lets callers consume decoded key/value data without copying in the parser.

## Dependencies
Depends on Linux integer types.

## Integration points
Included by `vpd.c` and `vpd_decode.c`.

## Risks
Callbacks receive pointers into the original buffer and must not outlive the mapping. Result-code values are simple integers, so callers must consistently treat nonzero as failure.

## Test/build signals
Compile coverage is tied to `CONFIG_GOOGLE_VPD`.
