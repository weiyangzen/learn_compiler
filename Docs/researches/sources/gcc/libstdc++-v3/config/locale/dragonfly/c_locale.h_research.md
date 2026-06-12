# Research: sources/gcc/libstdc++-v3/config/locale/dragonfly/c_locale.h

## Purpose
Defines the DragonFly BSD C-locale abstraction type and the formatting helper used by locale facets when converting values to text under a supplied locale.

## Important APIs/Data Structures
Defines `__c_locale` as `int*`, sets `_GLIBCXX_NUM_CATEGORIES` to `0`, and implements inline `__convert_from_v` that temporarily installs the passed locale with `uselocale`, formats with `vsnprintf`/`vsprintf`, and restores the previous locale.

## Control Flow
`__convert_from_v` saves the previous thread locale, switches to the target locale, runs the formatted output builtin with a varargs list, then restores the original locale before returning the byte count.

## Dependencies
Depends on `<clocale>`, `<xlocale.h>`, and compiler builtins such as `__builtin_vsnprintf`.

## Integration Points
Included by DragonFly locale facet implementations so numeric, monetary, and time formatting can work against per-thread locale objects instead of the process-global locale.

## Risks
Locale switching is thread-local but still easy to misuse; the helper must always restore the old locale, especially on formatting failures. The unusual `int*` representation of `__c_locale` also reflects OS-specific ABI details that callers must not reinterpret loosely.

## Test/Build Signals
Build signal: DragonFly locale backend selection. Test signal: locale-aware formatted output tests that run under installed DragonFly locales are the relevant downstream checks.
