# Research: sources/gcc/libstdc++-v3/config/os/hpux/ctype_configure_char.cc

## Purpose
Configures HP-UX narrow `ctype<char>` using the `__SB_masks` table and libc case conversion.

## Important APIs/Data Structures
- `classic_table()` returns `__SB_masks`.
- Constructors zero caches and bind the table unless overridden.
- `do_toupper` / `do_tolower` call libc.

## Control Flow
- This is a simple table-backed backend: the interesting platform-specific work is in selecting `__SB_masks` as the source.

## Dependencies
- Depends on HP-UX `__SB_masks` and libc case-conversion routines.

## Integration Points
- Provides the table consumed by the inline classifier.

## Risks
- The implementation is tied to a non-portable HP-UX detail (`__SB_masks`).

## Test/Build Signals
- Narrow table-backed classification and case-conversion tests are the most direct validation.
