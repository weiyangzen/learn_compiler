# Research: sources/gcc/libstdc++-v3/src/c++11/string-inst.cc

## Purpose
This file is the shared explicit-instantiation body for `basic_string<C>`, covering both the default SSO ABI and the legacy COW ABI depending on macro configuration. It also forces instantiation of several pre-C++17 constructors and internal construction helpers.

## Important APIs/Data Structures
It instantiates `basic_string<C>`, selected `operator+` overloads, iterator/pointer constructor forms, and ABI-specific internals: `_M_construct` overloads in the new ABI and `_S_construct` overloads in the old ABI. The file uses `typedef basic_string<C> S` and the macro `_GLIBCXX_DEFINING_STRING_INSTANTIATIONS` to suppress substitution by constrained constructors.

## Control Flow
There is no runtime behavior here, but the compile-time branching is important: if `_GLIBCXX_USE_CXX11_ABI` is true it emits new-ABI `_M_construct` templates, otherwise it emits classic `_S_construct` helpers. The character type defaults to `char` but can be overridden by includers such as `cow-wstring-inst.cc`.

## Dependencies
It includes `<string>` and depends on macros `C`, `_GLIBCXX_USE_CXX11_ABI`, and `_GLIBCXX_DEFINING_STRING_INSTANTIATIONS`. The comments explicitly mention historical overload behavior and a non-standard C++0x-era insert overload motivated by past bug compatibility.

## Integration Points
This file is reused directly for multiple ABI and character-type combinations, making it the core symbol generator for libstdc++ string support. Stream, locale, exception, and container code all depend indirectly on these instantiations.

## Risks
Because the file intentionally instantiates legacy constructor forms and ABI-specific internals, maintenance mistakes can easily become ODR, ABI, or overload-resolution regressions. The shared-body approach also means a single change affects both `string` and `wstring` paths.

## Test/Build Signals
Strong validation includes construction from pointer/iterator ranges, concatenation operators, and cross-ABI linkage for both `string` and `wstring`. Regressions often surface as missing mangled symbols rather than direct runtime failures.
