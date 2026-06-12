# Research: sources/llvm-project/libcxx/include/__locale_dir/support/no_locale/strtonum.h

## Purpose

`support/no_locale/strtonum.h` provides numeric string-to-floating wrappers that ignore the locale argument.

## Important APIs and Data Structures

- `__strtof(const char*, char**, __locale_t)` calls `std::strtof`.
- `__strtod(const char*, char**, __locale_t)` calls `std::strtod`.
- `__strtold(const char*, char**, __locale_t)` calls `std::strtold`.

## Control Flow

Each inline wrapper simply forwards the input and end pointer to the standard C conversion function while discarding `__locale_t`.

## Dependencies

The header depends on `__config` and `<cstdlib>`.

## Integration Points

Reduced-locale platform support headers include this file to satisfy the header-required numeric conversion part of `locale_base_api.h`.

## Risks

Parsing uses the active/global C locale rather than the requested locale. Higher-level numeric facets that expect C-locale conversion must ensure callers pass normalized tokens compatible with `std::strto*`.

## Test and Build Signals

Signals include no-locale numeric parsing tests, float/double/long double overload coverage, invalid token end-pointer tests, and builds on platforms without `strto*_l`.
