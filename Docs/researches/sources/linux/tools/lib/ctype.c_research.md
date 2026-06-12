# Research: sources/linux/tools/lib/ctype.c

## Purpose
Provides the kernel-style `_ctype` classification table for tools code using Linux ctype macros.

## Important APIs/Data Structures
Defines `const unsigned char _ctype[]`, a 256-entry lookup table whose flags include control, space, digit, uppercase, lowercase, hex digit, punctuation, and hard-space classes from `linux/ctype.h`.

## Control Flow
There is no runtime control flow. Classification macros index into `_ctype` to answer predicates such as digit, alpha, space, and hex.

## Dependencies
Includes `linux/ctype.h` and `linux/compiler.h`. The meanings of `_C`, `_S`, `_SP`, `_P`, `_D`, `_U`, `_L`, and `_X` come from the kernel header.

## Integration Points
Used by tools code compiled outside the kernel that expects kernel ctype semantics and symbols.

## Risks
The table is byte-oriented and not locale-aware. Values above 127 are classified according to the kernel table, not libc locale behavior. Mismatch between this table and `linux/ctype.h` flag definitions would break all predicates.

## Test/Build Signals
Build validates that the table symbol and flag macros match. Tests should compare expected classifications for ASCII controls, whitespace, digits, hex letters, punctuation, DEL, and representative high-bit bytes.
