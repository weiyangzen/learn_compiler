# Research: sources/gcc/libiberty/strcasecmp.c

## Purpose
Implements an ASCII-oriented, case-insensitive `strcmp` replacement for hosts that do not provide `strcasecmp`.

## Important APIs/Data Structures
Public API: `int strcasecmp (const char *s1, const char *s2)`. The key data structure is the static 256-entry `charmap` table that folds uppercase and lowercase bytes to a common comparison domain.

## Control Flow
The function advances through both strings byte by byte, maps each byte through `charmap`, returns the mapped difference on the first mismatch, and returns zero when both strings end on the same byte. There is no locale path and no allocation.

## Dependencies
Includes `ansidecl.h` and `stddef.h`. All behavior is self-contained in the lookup table.

## Integration Points
Useful for libiberty code that needs deterministic ASCII case folding independent of host locale support.

## Risks
The table is fixed to ASCII-like encodings, not locale-aware case folding, so results differ from Unicode or locale-sensitive expectations. Signed-char pitfalls are avoided by explicit casts to `unsigned char`, but callers still only get byte-wise semantics.

## Test/Build Signals
There is no dedicated test in the listed files. The large static lookup table is the main maintenance surface and the clearest build signal.
