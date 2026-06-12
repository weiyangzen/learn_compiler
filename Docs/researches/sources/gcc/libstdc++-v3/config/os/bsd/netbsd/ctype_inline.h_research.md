# Research: sources/gcc/libstdc++-v3/config/os/bsd/netbsd/ctype_inline.h

## Purpose
Inlines NetBSD narrow `ctype<char>` classification entirely through the stored table and unsigned-character indexing.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not`, all indexed through `(unsigned char)`.

## Control Flow
- Table-only control flow; there is no rune or locale-global fallback.

## Dependencies
- Depends on the table from `ctype_configure_char.cc` and the masks from `ctype_base.h`.

## Integration Points
- This is the hot path for NetBSD narrow classification.

## Risks
- A wrong table or missing unsigned-char cast would break classification badly.

## Test/Build Signals
- Scan tests over the full byte range are the most direct validation.
