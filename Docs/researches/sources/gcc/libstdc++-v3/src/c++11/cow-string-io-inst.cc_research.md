# Research: sources/gcc/libstdc++-v3/src/c++11/cow-string-io-inst.cc

## Purpose
This file provides explicit iostream-related instantiations for the old copy-on-write `std::string` ABI. It exists only for dual-ABI builds and duplicates the same operator/getline coverage that the SSO string ABI gets elsewhere.

## Important APIs/Data Structures
The concrete symbols instantiated here are `operator>>(basic_istream<char>&, string&)`, `operator<<(basic_ostream<char>&, const string&)`, and the two `getline` overloads for `std::string`. The only stateful dependency is the old-ABI `std::string`, selected by forcing `_GLIBCXX_USE_CXX11_ABI` to `0`.

## Control Flow
There is no runtime logic. Compilation either fails early if `_GLIBCXX_USE_DUAL_ABI` is false, or emits the explicit template instantiations into the library.

## Dependencies
The file includes `<istream>` and `<ostream>` and relies on the headers to expose the operator and `getline` templates. ABI selection is driven by preprocessor macros, not runtime checks.

## Integration Points
This translation unit contributes concrete symbols consumed by stream extraction/insertion code when binaries use the legacy string ABI. The comment explicitly ties it to equivalent SSO instantiations in the older `c++98/misc-inst.cc` path.

## Risks
The main risk is ABI skew: compiling it without dual-ABI support would export the wrong symbol set, which is why it hard-errors. Because it only instantiates templates, behavioral bugs are unlikely here unless declarations drift from the headers.

## Test/Build Signals
Build success requires a dual-ABI configuration and correct old-ABI string selection. Useful validation signals are successful linkage of old-ABI stream/string code and absence of duplicate or missing operator symbols.
