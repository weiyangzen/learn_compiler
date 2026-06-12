# Research: sources/gcc/libstdc++-v3/config/os/mingw32-w64/ctype_inline.h

## Purpose
Inlines MinGW-w64 narrow `ctype<char>` classification over the explicit libstdc++ table.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not` as direct table lookups.

## Control Flow
- No fallback path exists.

## Dependencies
- Depends on the synthetic mask/table contract created by `ctype_base.h` and `ctype_configure_char.cc`.

## Integration Points
- Provides the hot path for narrow classification on MinGW-w64.

## Risks
- Table mistakes are immediately user-visible because there is no secondary classifier.

## Test/Build Signals
- Parser and scan tests over ASCII provide direct coverage.
