# Research: sources/llvm-project/libcxx/include/__cxx03/__locale_dir/locale_base_api/android.h

## Purpose
Selects Android locale fallbacks and missing POSIX locale helpers needed by libc++.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `strtof_l`, `strtof`, `strtod_l`, `strtod`. Notable configuration or feature switches include standard libc++ include guards/configuration only.

## Control Flow
The header participates in compile-time platform selection or defines small wrappers. Callers use normalized `__libcpp_*_l` names while this layer maps to native locale APIs or guarded global-locale fallbacks.

## Dependencies
Direct includes: `<__cxx03/stdlib.h>`, `<xlocale.h>`, `<__cxx03/android/api-level.h>`.

## Integration Points
Used by locale, IO, and numeric conversion code through the normalized libc++ locale wrapper API.

## Risks
Locale behavior differs by libc/CRT. Missing `_l` functions, global locale fallbacks, wide-character feature gates, and variadic formatting signatures are the main portability hazards.

## Test/Build Signals
Platform build bots are the key signal; compile and run locale/numeric conversion tests on the targeted libc or CRT.
