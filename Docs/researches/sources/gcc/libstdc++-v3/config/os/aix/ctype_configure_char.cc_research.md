# Research: sources/gcc/libstdc++-v3/config/os/aix/ctype_configure_char.cc

## Purpose
Constructs the AIX narrow `ctype<char>` facet and leaves classification to either an explicit table or AIX locale internals.

## Important APIs/Data Structures
- `classic_table()` returns `0`.
- Constructors initialize `_M_table`, `_M_widen`, `_M_narrow`, and cache flags.
- `do_toupper` / `do_tolower` call libc case conversion.

## Control Flow
- A null classic table means the inline header’s fallback-to-AIX-locale-object path is the normal runtime classifier when no custom table is supplied.
- Constructors only zero caches and preserve the chosen table source.

## Dependencies
- Depends on `<locale>`, `<cstdlib>`, `<cstring>`, and the AIX locale globals consumed later by `ctype_inline.h`.

## Integration Points
- Works in lockstep with the fallback classifier in `ctype_inline.h`.

## Risks
- Any drift between this null-table policy and the inline fallback breaks classification immediately.

## Test/Build Signals
- Useful tests exercise both caller-supplied tables and fallback-to-locale-object classification.
