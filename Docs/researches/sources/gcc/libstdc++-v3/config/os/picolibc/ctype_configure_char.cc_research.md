# Research: sources/gcc/libstdc++-v3/config/os/picolibc/ctype_configure_char.cc

## Purpose
Configures picolibc narrow `ctype<char>` around `_ctype_wide + 1` and ASCII arithmetic case conversion.

## Important APIs/Data Structures
- `classic_table()` returns `_ctype_wide + 1`.
- Constructors zero caches and install the table.
- `do_toupper` / `do_tolower` use classification-guarded ASCII arithmetic.

## Control Flow
- The backend mirrors the embedded/newlib pattern: explicit table source, simple constructors, and ASCII-only case conversion.

## Dependencies
- Depends on picolibc `_ctype_wide` and the masks from `ctype_base.h`.

## Integration Points
- Provides the narrow classification backend for picolibc targets.

## Risks
- ASCII-only conversion and table/mask drift are the main risks.

## Test/Build Signals
- ASCII class/case and `blank` tests are the most relevant direct validation.
