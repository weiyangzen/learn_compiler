# Research: sources/llvm-project/libcxx/include/__cxx03/__locale_dir/locale_base_api.h

## Purpose
Selects the platform-specific locale base API layer used by libc++ locale and numeric conversion code.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `defined`, `__libcpp_mb_cur_max_l`, `__libcpp_btowc_l`, `__libcpp_wctob_l`, `__libcpp_wcsnrtombs_l`, `__libcpp_wcrtomb_l`, `__libcpp_mbsnrtowcs_l`, `__libcpp_mbrtowc_l`, `__libcpp_mbtowc_l`, `__libcpp_mbrlen_l`, `__libcpp_localeconv_l`, `__libcpp_mbsrtowcs_l`, `__libcpp_snprintf_l`, `__libcpp_asprintf_l`, `__libcpp_sscanf_l`, `strtof_l`, `strtod_l`, `strtold_l`, `strtoll_l`, `strtoull_l`, `newlocale`, `freelocale`, `islower_l`, `isupper_l`. Notable configuration or feature switches include `__MVS__`, `_LIBCPP_LIBC_NEWLIB`.

## Control Flow
The header participates in compile-time platform selection or defines small wrappers. Callers use normalized `__libcpp_*_l` names while this layer maps to native locale APIs or guarded global-locale fallbacks.

## Dependencies
Direct includes: none beyond the include guard.

## Integration Points
Used by locale, IO, and numeric conversion code through the normalized libc++ locale wrapper API.

## Risks
Locale behavior differs by libc/CRT. Missing `_l` functions, global locale fallbacks, wide-character feature gates, and variadic formatting signatures are the main portability hazards.

## Test/Build Signals
Platform build bots are the key signal; compile and run locale/numeric conversion tests on the targeted libc or CRT.
