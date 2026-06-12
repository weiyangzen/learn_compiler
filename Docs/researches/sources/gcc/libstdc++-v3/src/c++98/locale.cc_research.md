# Research: sources/gcc/libstdc++-v3/src/c++98/locale.cc

## Purpose
This file implements large parts of `std::locale`, including category constants, lifetime/reference management, facet/cache installation, locale naming/equality, classic C locale initialization, and facet-id indexing.

## Important APIs/Data Structures
- `locale`, `locale::facet`, `locale::_Impl`, and `locale::id`
- Static globals: `locale::_S_classic`, `locale::_S_global`, `locale::facet::_S_c_locale`, `locale::id::_S_refcount`
- `_M_facets`, `_M_caches`, `_M_names`
- `get_locale_cache_mutex()`
- `_M_install_facet`, `_M_install_cache`, `_M_replace_facet`, `_M_replace_category`
- `locale::name()`, `locale::_S_normalize_category()`, `locale::id::_M_id()`

## Control Flow
Major flows include:
1. Locale copy/assign/destruct manipulate `_Impl` reference counts, with special treatment for `_S_classic`.
2. `name()` returns `*`, a shared category name, or a semicolon-separated composite category string.
3. `_S_normalize_category()` maps C locale constants like `LC_TIME` into `std::locale::category` bits or throws on unknown categories.
4. `_Impl` clone construction deep-copies facet/cache arrays and category-name strings.
5. `_M_install_facet()` grows facet/cache arrays, handles dual-ABI facet twins, replaces existing facets, and invalidates all caches.
6. `_M_install_cache()` serializes cache installation with a mutex and duplicates cache entries for twinned facets when dual ABI is enabled.
7. `facet::_S_get_c_locale()` lazily initializes the underlying C locale object, with `gthread_once` when threads are active.
8. `locale::id::_M_id()` lazily assigns stable numeric IDs, using atomics or a mutex depending on thread and lock-free support.

## Dependencies
- `<clocale>`, `<cstring>`, `<cctype>`, `<cwctype>`, `<locale>`
- `<ext/concurrence.h>` for mutexes and threading helpers
- Optional dual-ABI and long-double-compat machinery

## Integration Points
- Central infrastructure for virtually all locale facets and locale-aware iostream/formatting code.
- Cooperates with facet implementations elsewhere and with locale caches used by formatting/parsing code.

## Risks
- Complex memory ownership across facets, caches, and category-name strings.
- Thread-safety is subtle around lazy facet ID assignment and cache installation.
- Dual-ABI facet twinning adds nontrivial replacement/install behavior.

## Test/Build Signals
- Important checks include locale copy/assign/destruct correctness, facet replacement, cache invalidation, stable `locale::id` assignment under threads, and correct `name()` rendering for simple and composite locales.
