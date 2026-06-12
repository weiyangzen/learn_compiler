# Research: sources/gcc/libstdc++-v3/config/os/bsd/freebsd/ctype_configure_char.cc

## Purpose
Configures FreeBSD narrow `ctype<char>` using a null classic table and libc case conversion.

## Important APIs/Data Structures
- `classic_table()` returns `0`.
- Constructors zero caches and preserve a caller table if one exists.
- `do_toupper` / `do_tolower` call libc.

## Control Flow
- Runtime classification typically falls back to the inline BSD/rune implementation because no classic table is installed by default.

## Dependencies
- Depends on FreeBSD libc and the inline fallback path.

## Integration Points
- Pairs with `ctype_inline.h` for narrow classification on FreeBSD.

## Risks
- The null-table model creates tight coupling with the inline rune fallback.

## Test/Build Signals
- Tests should cover fallback classification and case conversion.
