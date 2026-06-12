# Research: sources/gcc/libstdc++-v3/src/c++11/locale-inst-monetary.h

## Purpose
This header contributes explicit instantiations for the monetary locale facets and their key member templates. It is designed to be included repeatedly for different character types, string ABIs, and possibly long-double variants.

## Important APIs/Data Structures
It instantiates `use_facet`/`has_facet` accessors for `money_put<C>` and `money_get<C>`, the facet classes themselves inside `_GLIBCXX_BEGIN_NAMESPACE_LDBL_OR_CXX11`, and the internal template members `money_get::_M_extract<true/false>` and `money_put::_M_insert<true/false>`.

## Control Flow
There is no runtime logic here. Preprocessor configuration supplies `C`, and the header expands to the appropriate template instantiation set.

## Dependencies
It requires `C` to be defined by the includer and includes `facet_inst_macros.h`. The actual facet implementations come from `<locale>` as included by the surrounding translation unit.

## Integration Points
`locale-inst.cc` includes this header to populate monetary facet symbols for `char` and `wchar_t`, and for both old and new string ABIs where needed. It is a shared building block in the locale symbol matrix.

## Risks
Because the header is multiply included intentionally, include-order and macro correctness are critical. Any mismatch between namespace selection and the intended ABI or long-double mode could produce duplicate or missing symbols.

## Test/Build Signals
Validation should cover money parsing and formatting facets, including `use_facet`/`has_facet` linkage. Cross-ABI locale builds are especially relevant because that is why the header is split out.
