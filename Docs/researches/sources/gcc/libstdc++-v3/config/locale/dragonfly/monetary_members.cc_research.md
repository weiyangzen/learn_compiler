# Research: sources/gcc/libstdc++-v3/config/locale/dragonfly/monetary_members.cc

## Purpose
Implements DragonFly `moneypunct` facet initialization for all `char`/`wchar_t` and international/local forms, translating `localeconv_l` results into libstdc++ cache objects and formatting patterns.

## Important APIs/Data Structures
Defines helper pattern construction logic and the `_M_initialize_moneypunct` plus destructor bodies for `moneypunct<char,true>`, `moneypunct<char,false>`, `moneypunct<wchar_t,true>`, and `moneypunct<wchar_t,false>`. It fills `__moneypunct_cache` fields such as decimal point, thousands separator, grouping, currency symbol, signs, fraction digits, and positive/negative patterns.

## Control Flow
Each initializer lazily allocates `_M_data`, then either seeds classic `"C"` defaults or queries `localeconv_l` for a named locale. It copies/allocates grouping strings and signs, handles special cases like defaulting to `()` for some negative-sign encodings, constructs `money_base::pattern` values through `_S_construct_pattern`, and leaves destructors to free any owned strings before deleting `_M_data`.

## Dependencies
Depends on `<locale>`, `<cstring>`, `<xlocale.h>`, `localeconv_l`, and libstdc++ monetary cache structures.

## Integration Points
Backs `std::moneypunct` on DragonFly, which stream monetary formatting/parsing depend on. It also relies on the DragonFly `c_locale` backend for locale object ownership.

## Risks
This file has the highest local complexity in the subset. Risks include leaking or double-freeing cached strings, misinterpreting `lconv` fields, and constructing invalid positive/negative patterns. Wide and narrow paths must stay behaviorally aligned even though they allocate/cache strings differently.

## Test/Build Signals
Build signal: DragonFly monetary backend. Test signal: locale monetary formatting/parsing tests across international and national forms, including grouping/sign edge cases, are the essential validation.
