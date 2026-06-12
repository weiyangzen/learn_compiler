# Research: sources/gcc/libstdc++-v3/config/os/gnu-linux/ctype_inline.h

## Purpose
Inlines GNU/Linux narrow `ctype<char>` classification directly against glibc-backed mask tables.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not` as `_M_table` lookups.

## Control Flow
- Pure table-driven control flow; no fallback path exists.

## Dependencies
- Depends on the constructor path in `ctype_configure_char.cc` and the glibc `_IS*` mask layout.

## Integration Points
- This is the hot path for narrow classification on glibc-based Linux.

## Risks
- Invalid table pointers or mask drift fail hard because there is no secondary classifier.

## Test/Build Signals
- Stream/parsing tests in locale-sensitive configurations are the strongest regression signal.
