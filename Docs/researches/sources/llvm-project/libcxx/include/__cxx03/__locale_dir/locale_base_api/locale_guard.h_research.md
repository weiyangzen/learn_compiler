# Research: sources/llvm-project/libcxx/include/__cxx03/__locale_dir/locale_base_api/locale_guard.h

## Purpose
Provides `__libcpp_locale_guard`, an RAII helper for temporarily switching the active C locale when a platform lacks direct locale-aware calls.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__libcpp_locale_guard`, `uselocale`, `_configthreadlocale`, `__setlocale`, `__get_locale`, `_strdup`, `__throw_bad_alloc`, `free`, `setlocale`. Notable configuration or feature switches include `_LIBCPP_LOCALE__L_EXTENSIONS`.

## Control Flow
The header participates in compile-time platform selection or defines small wrappers. Callers use normalized `__libcpp_*_l` names while this layer maps to native locale APIs or guarded global-locale fallbacks.

## Dependencies
Direct includes: `<__cxx03/__config>`, `<__cxx03/__locale> // for locale_t`, `<__cxx03/clocale>`.

## Integration Points
Used by locale, IO, and numeric conversion code through the normalized libc++ locale wrapper API.

## Risks
Locale behavior differs by libc/CRT. Missing `_l` functions, global locale fallbacks, wide-character feature gates, and variadic formatting signatures are the main portability hazards.

## Test/Build Signals
Platform build bots are the key signal; compile and run locale/numeric conversion tests on the targeted libc or CRT.
