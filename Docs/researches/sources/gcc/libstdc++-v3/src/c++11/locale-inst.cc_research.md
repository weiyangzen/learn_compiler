# Research: sources/gcc/libstdc++-v3/src/c++11/locale-inst.cc

## Purpose
This file is the shared locale-facet instantiation body used by both old-ABI and new-ABI wrappers. It emits facet classes, constructors, accessors, and selected helper functions for a chosen character type.

## Important APIs/Data Structures
It instantiates `moneypunct`, `numpunct`, `time_get`, `time_put`, `messages`, `collate`, `ctype_byname`, and `codecvt_byname`, plus cache structs and locale helper functions in the old ABI. It also uses `INSTANTIATE_FACET_ACCESSORS` and `INSTANTIATE_USE_FACET` to emit `use_facet`/`has_facet` coverage, and conditionally instantiates constructors taking `std::__cxx11::string`.

## Control Flow
There is no runtime control flow beyond the out-of-line `ctype_byname<C>::ctype_byname(const string&, size_t)` forwarding constructor. Most of the file is compile-time branching: some symbols are emitted only for the old ABI because they are not ABI-tagged, while string-taking constructors are emitted only for the new ABI.

## Dependencies
It includes `<locale>`, the numeric and monetary instantiation headers, and `facet_inst_macros.h`. Behavior is controlled by `C`, optional `C_is_char`, `_GLIBCXX_USE_CXX11_ABI`, `_GLIBCXX_USE_LONG_LONG`, and long-double compatibility macros.

## Integration Points
This file is the center of locale symbol generation in `src/c++11`: wrapper files select `char` vs `wchar_t` and old vs new ABI, then include this body. The resulting symbols support facet lookup, named-locale construction, and locale-aware numeric/time/money/text operations.

## Risks
The split between ABI-tagged and untagged symbols is subtle and explicitly documented in comments, so maintenance errors here would create ODR or linker failures. It also touches many facets at once, making regression scope broad when locale APIs change.

## Test/Build Signals
Coverage should include `use_facet`/`has_facet` linkage, named facet construction from strings, and representative locale-aware formatting/parsing operations across both ABIs and both character types where enabled.
