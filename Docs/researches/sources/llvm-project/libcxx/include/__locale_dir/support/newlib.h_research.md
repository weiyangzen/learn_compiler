# Research: sources/llvm-project/libcxx/include/__locale_dir/support/newlib.h

## Purpose

`support/newlib.h` implements the locale base API for Newlib targets.

## Important APIs and Data Structures

- `__locale_guard` switches/restores `locale_t` using `uselocale`.
- `_LIBCPP_*_MASK` macros expose locale category masks.
- `__locale_t` aliases `::locale_t`, and `__lconv_t` aliases `std::lconv`.
- Wrappers cover locale lifecycle, `strto*_l`, ctype/collation, wide-character classification, multibyte conversion, `strftime_l`, and formatted output.

## Control Flow

Direct locale-aware functions are forwarded where available. `localeconv`, `MB_CUR_MAX`, and multibyte conversions are guarded by temporary locale switching. Variadic `__snprintf` and `__asprintf` guard the locale and use `vsnprintf`/`vasprintf`.

## Dependencies

The file depends on Newlib/POSIX locale headers, stdio/cstdlib, ctype, string/time headers, optional wide-character headers, and `mbstate_t`.

## Integration Points

`locale_base_api.h` selects this implementation when `_LIBCPP_LIBC_NEWLIB` is true. Higher-level locale facets use its wrappers through `std::__locale`.

## Risks

Newlib configurations vary, especially around non-standard `vasprintf`, `wcsnrtombs`, and `mbsnrtowcs`. Guarded global operations must restore locale state. Embedded targets may have reduced locale data.

## Test and Build Signals

Signals include Newlib builds with localization enabled, embedded/no-wide-character variants, locale conversion tests, and formatted output allocation/error tests.
