# Research: sources/gcc/libstdc++-v3/config/locale/dragonfly/c_locale.cc

## Purpose
Implements the DragonFly BSD locale runtime wrappers for parsing numeric values and creating/cloning/destroying per-thread locale objects used by libstdc++ facets.

## Important APIs/Data Structures
Specializes `__convert_to_v` for `float`, `double`, and `long double` using `strtof_l`, `strtod_l`, and `strtold_l`. Implements `locale::facet::_S_create_c_locale`, `_S_destroy_c_locale`, `_S_clone_c_locale`, `_S_lc_ctype_c_locale`, and exports `locale::_S_categories` via `__gnu_cxx::category_names`.

## Control Flow
The numeric parsers call the locale-specific libc function, validate that the whole string was consumed, clamp infinities to finite maxima per libstdc++ defect handling, and set `failbit` on failure. Locale creation wraps `newlocale`, throws on unsupported names, cloning uses `duplocale`, destruction uses `freelocale` except for the shared classic locale, and `_S_lc_ctype_c_locale` duplicates a locale then swaps only its LC_CTYPE category.

## Dependencies
Depends on DragonFly/POSIX locale APIs from `<xlocale.h>` and `<langinfo.h>`, plus standard parsing helpers and libstdc++ exception support.

## Integration Points
This is the base locale runtime for the DragonFly-specific facet files. All those facets depend on these helpers to manage `__c_locale` objects and locale-aware numeric parsing.

## Risks
The implementation must preserve classic-locale lifetime and restore/clone semantics correctly. Any failure in `newlocale`/`duplocale` handling leaks resources or throws at facet construction time, while parse failure handling must stay aligned with libstdc++'s documented `num_get` behavior.

## Test/Build Signals
Build signal: compiled for DragonFly locale backends. Test signal: locale construction/destruction tests, `num_get` parsing edge cases, and named-locale installation tests on DragonFly are the meaningful checks.
