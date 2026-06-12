# Research: sources/llvm-project/libcxx/include/__locale_dir/support/bsd_like.h

## Purpose

`support/bsd_like.h` implements the locale base API for BSD-like platforms with rich `*_l` locale functions.

## Important APIs and Data Structures

- `_LIBCPP_*_MASK` macros mirror platform locale category masks.
- `__locale_t` aliases `::locale_t`; `__lconv_t` aliases `std::lconv` when building the library.
- Wrappers cover `newlocale`, `freelocale`, `setlocale`, `localeconv_l`, `strto*_l`, ctype/collation, wide-character conversions, `strftime_l`, and formatted output.
- Variadic `__snprintf` and `__asprintf` forward to `snprintf_l` and `asprintf_l`.

## Control Flow

Most functions are inline direct forwards. Library-only sections expose functions needed while building libc++ itself, while header-required functions such as `__strtod` and formatting helpers are always available under localization.

## Dependencies

The header includes C locale, ctype, stdio, stdlib, string, time, wide-character headers, optional `xlocale.h`, and `std::forward`.

## Integration Points

Apple, FreeBSD, and NetBSD selector headers include this file. Locale facets use the normalized wrappers from `std::__locale`.

## Risks

The implementation assumes BSD-style function names and signatures, including non-standard `asprintf_l`, `wcsnrtombs_l`, and `mbsnrtowcs_l`. Platform drift can produce compile failures or subtle locale behavior changes.

## Test and Build Signals

Signals include Apple/FreeBSD/NetBSD builds, direct `*_l` wrapper compile tests, localized formatting/parsing tests, and wide-character conversion coverage.
