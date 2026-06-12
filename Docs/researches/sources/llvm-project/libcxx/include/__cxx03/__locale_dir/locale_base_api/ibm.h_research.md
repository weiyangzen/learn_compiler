# Research: sources/llvm-project/libcxx/include/__cxx03/__locale_dir/locale_base_api/ibm.h

## Purpose
Provides IBM z/OS and related platform locale fallbacks for libc++ locale-aware conversion functions.

## Important APIs/Data Structures
Primary declarations and helpers observed in this header include `__setAndRestore`, `newlocale`, `uselocale`, `freelocale`, `strtoll_l`, `__newloc`, `strtoll`, `strtod_l`, `strtod`, `strtof_l`, `strtof`, `strtold_l`, `strtold`, `strtoull_l`, `strtoull`, `vasprintf`, `malloc`, `__builtin_va_copy`, `va_copy`, `vsnprintf`, `va_end`, `realloc`. Notable configuration or feature switches include `__MVS__`.

## Control Flow
The header participates in compile-time platform selection or defines small wrappers. Callers use normalized `__libcpp_*_l` names while this layer maps to native locale APIs or guarded global-locale fallbacks.

## Dependencies
Direct includes: `<__cxx03/locale.h>`, `<__cxx03/stdarg.h>`, `<__cxx03/stdio.h>`, `"cstdlib"`.

## Integration Points
Used by locale, IO, and numeric conversion code through the normalized libc++ locale wrapper API.

## Risks
Locale behavior differs by libc/CRT. Missing `_l` functions, global locale fallbacks, wide-character feature gates, and variadic formatting signatures are the main portability hazards.

## Test/Build Signals
Platform build bots are the key signal; compile and run locale/numeric conversion tests on the targeted libc or CRT.
