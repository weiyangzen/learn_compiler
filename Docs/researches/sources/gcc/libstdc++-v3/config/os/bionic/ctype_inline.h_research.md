# Research: sources/gcc/libstdc++-v3/config/os/bionic/ctype_inline.h

## Purpose
Inlines Bionic narrow `ctype<char>` classification purely through `_M_table` lookups.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not`, all using `static_cast<unsigned char>` indexing.

## Control Flow
- No fallback path exists; the stored table is authoritative.

## Dependencies
- Depends on the configured table from `ctype_configure_char.cc` and the masks from `ctype_base.h`.

## Integration Points
- This is the hot path for Bionic narrow classification.

## Risks
- Any incorrect table source breaks all classification because there is no secondary path.

## Test/Build Signals
- Parser and scan tests exercise most of this file’s behavior.
