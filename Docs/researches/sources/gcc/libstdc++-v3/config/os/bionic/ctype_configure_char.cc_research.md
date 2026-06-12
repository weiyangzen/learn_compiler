# Research: sources/gcc/libstdc++-v3/config/os/bionic/ctype_configure_char.cc

## Purpose
Configures the Bionic narrow `ctype<char>` facet from `_ctype_ + 1` and uses ASCII arithmetic for case conversion.

## Important APIs/Data Structures
- `classic_table()` returns `_ctype_ + 1`.
- Constructors zero widen/narrow caches and bind `_M_table`.
- `do_toupper` / `do_tolower` use facet classification plus ASCII arithmetic.

## Control Flow
- Construction is table-backed from the start.
- Case conversion checks the facet’s own `upper`/`lower` categories before adjusting `A`/`a`.

## Dependencies
- Depends on the Bionic `_ctype_` table and the masks from `ctype_base.h`.

## Integration Points
- Pairs with the table-only inline classifier for narrow character handling on Android.

## Risks
- Case conversion is intentionally ASCII-centric, and drift between `_ctype_` and the synthetic expectations would be visible immediately.

## Test/Build Signals
- Useful tests cover ASCII class/case handling and table-backed scans.
