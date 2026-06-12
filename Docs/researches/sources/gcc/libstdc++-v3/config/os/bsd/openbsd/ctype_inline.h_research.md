# Research: sources/gcc/libstdc++-v3/config/os/bsd/openbsd/ctype_inline.h

## Purpose
Inlines OpenBSD narrow `ctype<char>` classification directly against `_M_table`.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not`, all as direct table lookups.

## Control Flow
- No fallback path exists.

## Dependencies
- Depends on the table source installed by `ctype_configure_char.cc`.

## Integration Points
- This is the narrow classification hot path for OpenBSD.

## Risks
- Any table mismatch is immediately user-visible because there is no secondary classifier.

## Test/Build Signals
- Scan and classification tests exercise nearly all logic in this file.
