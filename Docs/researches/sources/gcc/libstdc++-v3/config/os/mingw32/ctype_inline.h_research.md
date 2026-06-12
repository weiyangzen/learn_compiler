# Research: sources/gcc/libstdc++-v3/config/os/mingw32/ctype_inline.h

## Purpose
Inlines MinGW32 narrow `ctype<char>` classification using the explicit libstdc++ table.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not` as direct table lookups.

## Control Flow
- No fallback path exists.

## Dependencies
- Depends on the synthetic mask/table contract created by `ctype_base.h` and `ctype_configure_char.cc`.

## Integration Points
- Provides the narrow classification hot path on MinGW32.

## Risks
- Table issues are immediately user-visible.

## Test/Build Signals
- Parser and scan tests over ASCII cover almost all of the behavior.
