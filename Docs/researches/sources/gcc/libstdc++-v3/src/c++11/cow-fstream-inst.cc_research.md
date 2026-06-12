# Research: sources/gcc/libstdc++-v3/src/c++11/cow-fstream-inst.cc

## Purpose
Forces explicit instantiation of `fstream` APIs that take `std::string` path arguments under the old copy-on-write string ABI.

## Important APIs/data structures
- Sets `_GLIBCXX_USE_CXX11_ABI 0` before including `<fstream>`.
- Explicitly instantiates `basic_filebuf::open`, `basic_ifstream`/`basic_ofstream`/`basic_fstream` constructors, and `open` methods taking `const std::string&`.
- Mirrors the same instantiations for `wchar_t` streams when wide-character support is enabled.

## Control flow
- Compile-time guard rejects non-dual-ABI builds.
- The entire file is a sequence of template instantiation declarations; there is no runtime logic.

## Dependencies
- `<fstream>` and dual-ABI configuration.
- Only useful when extern-template support pulls instantiation units into the convenience library.

## Integration points
- Added to `extra_string_inst_sources` in `src/c++11/Makefile.am` when dual ABI is enabled.
- Ensures old-ABI `std::string` overload symbols are emitted even though the primary library build may default to the new ABI elsewhere.

## Risks
- Missing or stale instantiations surface as link-time undefined references or missing ABI symbols.
- This file assumes the old ABI layout and overload set remain intentionally supported in dual-ABI builds.

## Test/build signals
- Included only when both `ENABLE_DUAL_ABI` and `ENABLE_EXTERN_TEMPLATE` reach the relevant source lists.
- Symbol presence for `fstream` string-taking overloads is the main validation signal.
