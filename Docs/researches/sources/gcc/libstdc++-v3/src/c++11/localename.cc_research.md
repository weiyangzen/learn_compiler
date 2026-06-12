# Research: sources/gcc/libstdc++-v3/src/c++11/localename.cc

## Purpose
This file implements named-locale construction and category composition for `std::locale`. It parses locale names and environment variables, constructs locale implementations, and replaces category subsets across locale objects.

## Important APIs/Data Structures
Key APIs are `locale::locale(const char*)`, the two category-composing constructors, `_M_coalesce`, `locale::_Impl::_Impl(const char*, size_t)`, and `_Impl::_M_replace_categories`. Important state includes `_M_facets`, `_M_caches`, `_M_names`, `_S_categories_size`, and the `num_facets` constant used to size storage.

## Control Flow
`locale::locale(const char*)` special-cases `"C"`/`"POSIX"`, otherwise builds a locale name either from the explicit argument or from `LC_ALL`, `LANG`, and individual `LC_*` environment variables. `_Impl(const char*, size_t)` creates the underlying C locale, parses semicolon-separated category names if present, constructs all standard facets for the resolved locale names, and optionally initializes extra facets before destroying temporary C locale handles.

## Dependencies
It includes `<clocale>`, `<cstring>`, `<cstdlib>`, and `<locale>`, and uses locale helper functions such as `_S_create_c_locale`, `_S_lc_ctype_c_locale`, and `_S_destroy_c_locale`. It also depends on facet constructors for all standard locale categories and optional Unicode/char8_t codecvt facets.

## Integration Points
This file is the runtime path for `std::locale("name")` and locale composition via category masks. It connects process environment variables, C locale handles, and C++ facet arrays.

## Risks
This code manually allocates and replaces category name arrays and facet tables, so exception safety during partial construction matters. Environment-derived locale strings are another sensitive area because malformed composite names or mismatched category ordering could produce hard-to-debug behavior.

## Test/Build Signals
Good signals include constructing locales from explicit names, empty-string environment selection, mixed-category locale strings, and category composition with `locale::none` and individual masks. Exception-safety tests around invalid locale names are especially relevant.
