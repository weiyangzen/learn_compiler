# Research: sources/gcc/libstdc++-v3/src/c++98/codecvt.cc

## Purpose
This file defines the standard `std::codecvt` facet specializations that libstdc++ must provide out of line for classic locales. It also emits the `locale::id` objects for those standard facets.

## Important APIs/Data Structures
- `locale::id codecvt<char, char, mbstate_t>::id;` and the optional wide-character counterpart provide the facet identifiers.
- Constructors and destructors manage `_M_c_locale_codecvt` using `_S_get_c_locale`, `_S_clone_c_locale`, and `_S_destroy_c_locale`.
- `do_out`, `do_in`, and `do_unshift` implement the trivial `char` passthrough behavior.
- `do_encoding`, `do_always_noconv`, `do_length`, and `do_max_length` provide the facet metadata contract.

## Control Flow
- The `char` specialization reports `noconv` and leaves input/output pointers untouched, reflecting an identity conversion.
- The `wchar_t` specialization only defines the pieces that must differ, notably reporting `do_always_noconv() == false`.
- Locale-handle lifetime is acquired in constructors and released in destructors.

## Dependencies
- Includes `<locale>`.
- Depends on the internal locale support APIs exposed through the facet base classes and `__c_locale` abstractions.
- Wide-character pieces are gated by `_GLIBCXX_USE_WCHAR_T`.

## Integration Points
- This file backs the standard locale facet APIs used by iostreams and locale-aware conversions throughout libstdc++.
- It is one of the configure-neutral locale runtime sources in the C++98 subtree.

## Risks
- `codecvt` is historically tricky and partially deprecated; behavior changes here can have broad compatibility fallout in old code.
- The comment explicitly notes `do_unshift` for `wchar_t` is “probably wrong for stateful encodings,” which marks a known limitation.

## Test/Build Signals
- The DR19 comments on `noconv` semantics point to standards-conformance intent and likely regression coverage.
- Wide-character behavior should be considered separately from the narrow-character identity path.
