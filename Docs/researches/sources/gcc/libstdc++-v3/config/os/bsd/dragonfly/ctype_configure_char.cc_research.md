# Research: sources/gcc/libstdc++-v3/config/os/bsd/dragonfly/ctype_configure_char.cc

## Purpose
Configures DragonFly narrow `ctype<char>` with a null classic table and rune-based fallback classification.

## Important APIs/Data Structures
- `classic_table()` returns `NULL`.
- Constructors preserve locale state around setup, zero caches, and keep `_M_table` null unless a caller table is supplied.
- `do_toupper` / `do_tolower` call libc.

## Control Flow
- Runtime classification normally flows into the inline `__istype` / `__maskrune` fallback because the classic table is null.

## Dependencies
- Depends on DragonFly libc, `setlocale`, and the matching inline fallback.

## Integration Points
- Works with `ctype_inline.h` to form the DragonFly narrow classifier.

## Risks
- Locale restoration plus null-table fallback is more fragile than a fixed classic table.

## Test/Build Signals
- Tests should cover fallback classification and locale restoration around construction.
