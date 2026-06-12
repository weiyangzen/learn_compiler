# Research: sources/gcc/libstdc++-v3/src/c++11/cow-locale_init.cc

## Purpose
Initializes locale facets and `locale::name()` behavior using the legacy copy-on-write string ABI, so dual-ABI builds can still provide old-ABI locale internals.

## Important APIs/data structures
- Uses placement-new buffers for classic-locale facet singletons such as `collate`, `numpunct`, `moneypunct`, `money_get`, `money_put`, `time_get`, and `messages`.
- Defines two overloads of `locale::_Impl::_M_init_extra(...)`: one for classic caches and one for locale-backed construction from C locale objects.
- Provides `locale::name() const` returning an old-ABI `std::string`.

## Control flow
- Rejects non-dual-ABI builds at compile time.
- In the classic-locale overload, reconstructs facet objects in static buffers, then populates cache slots only after all facets exist.
- In the locale-backed overload, heap-allocates facets based on `__c_locale` handles and category names.
- `locale::name()` returns `*` for unnamed locales, a single shared name when categories match, or a semicolon-delimited category assignment list otherwise.

## Dependencies
- `<locale>` with `_GLIBCXX_USE_CXX11_ABI 0`.
- Internal facet/cache types such as `__numpunct_cache`, `__moneypunct_cache`, and locale implementation members.

## Integration points
- Added to the dual-ABI source set in `src/c++11/Makefile.am`.
- Supplies old-ABI locale initialization paths alongside the primary C++11-ABI locale code.

## Risks
- This code depends on private locale internals and cache indexing, so structural changes in locale implementation would have ABI consequences.
- Placement-new into static buffers requires careful size/alignment stability.

## Test/build signals
- Built only for dual-ABI configurations.
- Validation should exercise classic locale creation, named locale construction, and `locale::name()` results under old-ABI string expectations.
