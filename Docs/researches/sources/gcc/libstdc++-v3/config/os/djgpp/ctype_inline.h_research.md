# Research: sources/gcc/libstdc++-v3/config/os/djgpp/ctype_inline.h

## Purpose
Inlines DJGPP narrow `ctype<char>` classification entirely through the configured table.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not`, all indexed through `static_cast<unsigned char>`.

## Control Flow
- Table-only control flow; no fallback path exists.

## Dependencies
- Depends on the table and masks installed by the DJGPP configure file.

## Integration Points
- This is the narrow classification hot path on DJGPP.

## Risks
- Table corruption or indexing mismatches are fatal because there is no fallback.

## Test/Build Signals
- Scan tests across the full byte range are the strongest direct coverage.
