# Research: sources/gcc/libstdc++-v3/config/locale/gnu/c_locale.h

## Purpose
Defines the GNU/glibc `__c_locale` abstraction and the locale-aware formatting helper that uses glibc thread-local locale switching.

## Important APIs/Data Structures
Defines `_GLIBCXX_C_LOCALE_GNU`, sets `_GLIBCXX_NUM_CATEGORIES` to `6`, typedefs `__c_locale` to `__locale_t`, declares `__gnu_cxx::__uselocale`, and implements inline `__convert_from_v` using `__uselocale` plus `vsnprintf`/`vsprintf`.

## Control Flow
`__convert_from_v` saves the old glibc locale object with `__uselocale`, optionally copies the old locale name for restoration bookkeeping, installs the target locale, formats the string, and restores the original locale object.

## Dependencies
Depends on `<clocale>`, glibc `uselocale` support, and compiler builtins for formatting.

## Integration Points
Included by GNU locale facet implementations so they can format under a per-thread locale object instead of mutating the process-global locale.

## Risks
Correct restoration of the previous locale object is mandatory. Because this backend relies on glibc-specific types and functions, using it outside the intended libc environment would fail at build or runtime.

## Test/Build Signals
Build signal: GNU/glibc locale configuration. Test signal: locale-aware formatted output tests under multiple installed locales on glibc are the direct signal.
