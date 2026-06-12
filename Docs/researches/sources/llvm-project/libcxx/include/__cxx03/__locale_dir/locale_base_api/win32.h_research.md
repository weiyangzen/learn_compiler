# Research: sources/llvm-project/libcxx/include/__cxx03/__locale_dir/locale_base_api/win32.h

## Purpose
Maps libc++ locale base operations onto Windows CRT locale APIs and fills gaps needed by locale and numeric conversion code.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__lconv_storage`, `c_str`, `__get`, `locale_t`, `__lc_`, `__store_lconv`, `newlocale`, `localeconv_l`, `mbrlen_l`, `wcrtomb_l`, `btowc_l`, `wctob_l`, `MB_CUR_MAX_L`, `strtof_l`, `strtold_l`, `_islower_l`, `_isupper_l`, `strftime_l`, `snprintf_l`, `asprintf_l`, `vasprintf_l`. Notable configuration or feature switches include `_WIN32`.

## Control Flow
The header participates in compile-time platform selection or defines small wrappers. Callers use normalized `__libcpp_*_l` names while this layer maps to native locale APIs or guarded global-locale fallbacks.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/cstddef>`, `<__cxx03/locale.h> // _locale_t`, `<__cxx03/stdio.h>`, `<__cxx03/string>`.

## Integration Points
Used by locale, IO, and numeric conversion code through the normalized libc++ locale wrapper API.

## Risks
Locale behavior differs by libc/CRT. Missing `_l` functions, global locale fallbacks, wide-character feature gates, and variadic formatting signatures are the main portability hazards.

## Test/Build Signals
Platform build bots are the key signal; compile and run locale/numeric conversion tests on the targeted libc or CRT.
