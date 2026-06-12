# Research: sources/llvm-project/libcxx/include/__cxx03/__locale_dir/locale_base_api/bsd_locale_fallbacks.h

## Purpose
Implements BSD-style `_l` locale function fallbacks by using `__libcpp_locale_guard` around global-locale C library calls.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__libcpp_mb_cur_max_l`, `__current`, `__libcpp_btowc_l`, `btowc`, `__libcpp_wctob_l`, `wctob`, `__libcpp_wcsnrtombs_l`, `wcsnrtombs`, `__libcpp_wcrtomb_l`, `wcrtomb`, `__libcpp_mbsnrtowcs_l`, `mbsnrtowcs`, `__libcpp_mbrtowc_l`, `mbrtowc`, `__libcpp_mbtowc_l`, `mbtowc`, `__libcpp_mbrlen_l`, `mbrlen`, `__libcpp_localeconv_l`, `localeconv`, `__libcpp_mbsrtowcs_l`, `mbsrtowcs`, `va_start`, `vsnprintf`. Notable configuration or feature switches include `_LIBCPP_HAS_NO_WIDE_CHARACTERS`.

## Control Flow
The header participates in compile-time platform selection or defines small wrappers. Callers use normalized `__libcpp_*_l` names while this layer maps to native locale APIs or guarded global-locale fallbacks.

## Dependencies
Direct includes: `<__cxx03/__locale_dir/locale_base_api/locale_guard.h>`, `<__cxx03/cstdio>`, `<__cxx03/stdlib.h>`, `<stdarg.h>`.

## Integration Points
Used by locale, IO, and numeric conversion code through the normalized libc++ locale wrapper API.

## Risks
Locale behavior differs by libc/CRT. Missing `_l` functions, global locale fallbacks, wide-character feature gates, and variadic formatting signatures are the main portability hazards.

## Test/Build Signals
Platform build bots are the key signal; compile and run locale/numeric conversion tests on the targeted libc or CRT.
