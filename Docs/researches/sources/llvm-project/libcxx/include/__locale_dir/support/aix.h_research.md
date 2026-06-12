# Research: sources/llvm-project/libcxx/include/__locale_dir/support/aix.h

## Purpose

`support/aix.h` implements the libc++ locale base API for AIX, mapping `std::__locale` wrappers to AIX C library locale functions and guarded fallbacks.

## Important APIs and Data Structures

- `__locale_guard` switches the active thread locale with `uselocale` and restores it.
- `_LIBCPP_*_MASK` macros map to AIX locale category masks.
- `__locale_t` and `__lconv_t` alias AIX `locale_t` and `std::lconv`.
- Wrappers cover locale management, `strto*`, character/collation APIs, multibyte conversions, `strftime`, `__snprintf`, and `__asprintf`.
- `__setAndRestore` supports guarded numeric conversions where direct locale APIs are missing or unsuitable.

## Control Flow

Most wrappers forward directly to AIX `*_l` functions. Some conversions and formatting temporarily switch locale through RAII guard objects. Variadic formatting helpers preserve format attributes and allocate dynamically when needed.

## Dependencies

The header depends on AIX locale C headers, wide-character headers when enabled, `std::forward`, and libc++ configuration macros.

## Integration Points

`locale_base_api.h` selects this file when `_AIX` is defined, giving all higher-level locale facets a uniform AIX implementation.

## Risks

Any wrapper that switches thread locale must restore it reliably. Wide-character and multibyte behavior depends on AIX-specific functions and `MB_CUR_MAX`. Variadic formatting wrappers must remain ABI and format-attribute compatible.

## Test and Build Signals

Signals include AIX libc++ builds, locale facet tests under non-C locales, wide-character conversion tests, formatting allocation tests, and locale restoration checks after guarded operations.
