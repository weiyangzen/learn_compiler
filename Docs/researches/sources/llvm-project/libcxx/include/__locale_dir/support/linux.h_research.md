# Research: sources/llvm-project/libcxx/include/__locale_dir/support/linux.h

## Purpose

`support/linux.h` implements the locale base API for Linux targets, mixing direct `*_l` calls with guarded global C functions for operations lacking portable locale variants.

## Important APIs and Data Structures

- `__locale_guard` switches and restores `locale_t` with `uselocale`.
- `_LIBCPP_*_MASK` macros map to Linux locale category masks.
- `__locale_t` aliases `::locale_t`; `__lconv_t` aliases `std::lconv`.
- Wrappers cover locale lifecycle, `strto*_l`, ctype/collation, wide-character conversions, `strftime_l`, `__snprintf`, and `__asprintf`.

## Control Flow

Direct `*_l` wrappers are used where available. `localeconv`, `MB_CUR_MAX`, and several multibyte conversion functions run under `__locale_guard`. Formatting helpers use `va_list`, guard the locale, and call `vsnprintf` or `vasprintf`.

## Dependencies

The header depends on Linux/POSIX C locale headers, wide-character headers when enabled, `std::lconv`, `mbstate_t`, and libc++ configuration macros.

## Integration Points

`locale_base_api.h` selects this file for `__linux__`. Numeric, money, time, and conversion facets call its wrappers through `std::__locale`.

## Risks

The implementation uses non-standard functions such as `vasprintf`, `wcsnrtombs`, and `mbsnrtowcs`. Guarded global calls must restore locale state even when errors occur. GCC-specific always-inline restrictions are handled with preprocessor guards.

## Test and Build Signals

Signals include Linux builds across glibc-like environments, localized parsing/formatting tests, wide-character conversion tests, and sanitizer/leak coverage for formatted allocation paths.
