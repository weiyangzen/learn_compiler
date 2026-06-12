# Research: sources/gcc/libstdc++-v3/config/os/newlib/ctype_inline.h

## Purpose
Inlines newlib narrow `ctype<char>` classification entirely through the stored table.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not`, all indexed through `static_cast<unsigned char>`.

## Control Flow
- No fallback path exists.

## Dependencies
- Depends on the table installed by `ctype_configure_char.cc` and the masks from `ctype_base.h`.

## Integration Points
- This is the narrow classification hot path for newlib.

## Risks
- Any `_ctype_` integration bug is immediately visible because there is no secondary classifier.

## Test/Build Signals
- Parser and scan tests cover most of the effective behavior.
