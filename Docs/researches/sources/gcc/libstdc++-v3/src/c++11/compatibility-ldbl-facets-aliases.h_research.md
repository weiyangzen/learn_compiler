# Research: sources/gcc/libstdc++-v3/src/c++11/compatibility-ldbl-facets-aliases.h

## Purpose
Publishes alias symbols that map standard locale facet member functions onto long-double compatibility implementations for 128-bit non-IEEE long-double targets.

## Important APIs/data structures
- Header-only macro `_GLIBCXX_LDBL_COMPAT(dbl, ldbl)` expands to weak `extern "C"` alias declarations.
- Separate alias blocks for `char` and `wchar_t` are selected by `C_is_char`.
- Covers `num_get`, `num_put`, `money_get`, and `money_put` member functions, plus extra alternate-128 aliases when `_GLIBCXX_LONG_DOUBLE_ALT128_COMPAT` is enabled.

## Control flow
- Refuses direct compilation unless `C` is predefined and `_GLIBCXX_LONG_DOUBLE_COMPAT` is active.
- Activates only for `__LONG_DOUBLE_128__ && !__LONG_DOUBLE_IEEE128__`.
- Emits a large set of weak aliases mapping standard mangled names to `__gnu_cxx_ldbl128` or `__gnu_cxx_ieee128` implementations.
- Restores diagnostics state after suppressing alias warnings.

## Dependencies
- Consumed textually by `compatibility-ldbl-alt128.cc` after defining `C` and optional `C_is_char`.
- Depends entirely on compiler support for symbol aliases and exact mangled names.

## Integration points
- Included from the long-double compatibility translation unit, not built on its own.
- Provides the ABI glue that lets existing locale facet symbol references resolve to compatibility implementations.

## Risks
- The header hard-codes mangled symbol names; any signature drift invalidates the alias set.
- Because aliases are weak and configuration-specific, failures can be link- or runtime-only on affected platforms.

## Test/build signals
- Indirectly exercised when `compatibility-ldbl-alt128.cc` is compiled.
- Validation requires symbol-table inspection and locale/stream behavior on the specific long-double compatibility targets.
