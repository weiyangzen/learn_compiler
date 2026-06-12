# Research: sources/gcc/libstdc++-v3/config/os/bsd/darwin/ctype_configure_char.cc

## Purpose
Configures Darwin narrow `ctype<char>` with no built-in classic table and direct libc case conversion.

## Important APIs/Data Structures
- `classic_table()` returns `0`.
- Constructors zero caches and preserve either a caller table or the null fallback.
- `do_toupper` / `do_tolower` call libc.

## Control Flow
- The normal runtime classifier is the rune-based fallback in `ctype_inline.h` because no classic table is installed by default.

## Dependencies
- Depends on Darwin libc and the rune-aware inline fallback.

## Integration Points
- Pairs with `ctype_inline.h` for narrow classification on macOS.

## Risks
- The null-table policy tightly couples this file to the inline fallback.

## Test/Build Signals
- Useful tests cover construction without a custom table and rune-based classification.
