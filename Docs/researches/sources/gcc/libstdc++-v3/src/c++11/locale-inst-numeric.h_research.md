# Research: sources/gcc/libstdc++-v3/src/c++11/locale-inst-numeric.h

## Purpose
This header emits explicit instantiations for numeric locale facets and their internal extraction/insertion helpers. It is shared across locale instantiation translation units via macro configuration.

## Important APIs/Data Structures
Depending on ABI mode it instantiates `use_facet`/`has_facet` for `num_get<C>` and `num_put<C>`, the `num_get`/`num_put` classes, `num_get::_M_extract_int` overloads for several integer types, and `num_put::_M_insert_int` / `_M_insert_float` overloads. The long-double namespace wrapper `_GLIBCXX_BEGIN_NAMESPACE_LDBL` is significant because some instantiations vary by long-double ABI.

## Control Flow
There is no runtime behavior. Preprocessor guards decide which symbols are instantiated only once in the old ABI and which template overloads are emitted for the current character type.

## Dependencies
The includer must define `C`, and this header includes `facet_inst_macros.h`. It relies on locale facet declarations from the surrounding source file and on `_GLIBCXX_USE_CXX11_ABI` / `_GLIBCXX_USE_LONG_LONG` configuration.

## Integration Points
`locale-inst.cc` uses this header to fill out the numeric facet part of the locale ABI surface. The internal `_M_extract_int` and `_M_insert_*` helpers are important because formatted numeric I/O depends on them, not just the public facet class templates.

## Risks
The explicit old-ABI-only guards exist because some types are not ABI-tagged; getting those guards wrong would create duplicate definitions. Numeric formatting/parsing coverage is broad, so omission of one overload could show up only for a narrow set of types.

## Test/Build Signals
Tests should cover locale-aware numeric extraction and insertion for signed, unsigned, and floating types, with wide-character coverage where available. Link success for `use_facet<num_get/num_put>` is also a direct signal.
