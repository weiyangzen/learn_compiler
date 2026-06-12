# Research: sources/gcc/libstdc++-v3/src/c++20/sstream-inst.cc

## Purpose
Provides explicit instantiations for new C++20 stringstream and stringbuf APIs, primarily move-aware constructors, allocator-aware constructors, `view()`, and rvalue-qualified `str()` accessors under the new string ABI.

## Important APIs/Data Structures
- Explicit instantiations for `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream`.
- For each character type, instantiates allocator-aware constructors, move/string-taking constructors, `str() const &`, `str() &&`, `view()`, and `str(string&&)`.
- Mirrors the set for `wchar_t` when `_GLIBCXX_USE_WCHAR_T` is enabled.

## Control Flow
There is no runtime execution logic. The file only requests emission of selected template specializations.

## Dependencies
- Forces `_GLIBCXX_USE_CXX11_ABI 1`.
- Includes `<sstream>`.

## Integration Points
This file is part of libstdc++’s extern-template strategy for C++20 stream classes. It centralizes emission of newer stringstream member functions that are otherwise header-defined templates.

## Risks
- ABI mode is fixed to the new SSO string implementation, so it must stay aligned with the old-ABI wrapper strategy used elsewhere.
- Missing an instantiation here can push code generation into user TUs or lead to link gaps depending on how headers are declared.

## Test/Build Signals
- `Makefile.am` and `Makefile.in` add this file only when `ENABLE_EXTERN_TEMPLATE` is enabled.
- The entire file is wrapped in `#if _GLIBCXX_USE_CXX11_ABI`.
