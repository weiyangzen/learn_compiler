# Research: sources/gcc/libstdc++-v3/config/os/newlib/ctype_configure_char.cc

## Purpose
Configures newlib narrow `ctype<char>` around `_ctype_ + 1` and ASCII arithmetic case conversion.

## Important APIs/Data Structures
- `classic_table()` returns `_ctype_ + 1`.
- Constructors zero caches and install the table.
- `do_toupper` / `do_tolower` use facet classification plus ASCII arithmetic.

## Control Flow
- Construction is purely table-backed; case conversion is intentionally narrow and ASCII-centric.

## Dependencies
- Depends on newlib `_ctype_` and the mask layout from `ctype_base.h`.

## Integration Points
- Supplies the narrow half of the newlib backend, while `config/locale/newlib/ctype_members.cc` handles `ctype_byname<char>` and `ctype<wchar_t>`.

## Risks
- ASCII-only case conversion and table/mask drift are the main risks.

## Test/Build Signals
- ASCII class/case tests are the most useful direct coverage.
