# Research: sources/gcc/libstdc++-v3/config/locale/dragonfly/numeric_members.cc

## Purpose
Implements DragonFly `numpunct` facet cache initialization for narrow and wide characters using `localeconv_l` data where available.

## Important APIs/Data Structures
Defines `_M_initialize_numpunct` and destructor bodies for `numpunct<char>` and `numpunct<wchar_t>`, populating `__numpunct_cache` fields such as grouping, decimal point, thousands separator, atoms tables, and true/false names.

## Control Flow
The initializers lazily allocate `_M_data`, fill classic defaults for the `"C"` locale, or query `localeconv_l` for named locales, copying grouping strings when usable and disabling grouping otherwise. Because POSIX locales do not expose localized boolean names, the implementation hardcodes `true`/`false` in both narrow and wide forms. Destructors free owned grouping buffers if present.

## Dependencies
Depends on `<locale>`, `<cstring>`, `<xlocale.h>`, and `localeconv_l`.

## Integration Points
Used by numeric formatting/parsing facets on DragonFly, especially streams that emit localized separators and grouping.

## Risks
Grouping-string handling is the main ownership risk. There is also an explicit feature limitation: localized true/false names are unavailable from POSIX locales, so callers always get English literals regardless of locale data.

## Test/Build Signals
Build signal: DragonFly numeric backend. Test signal: stream formatting tests for decimal separators/grouping and facet cache lifetime tests on DragonFly locales are the useful checks.
