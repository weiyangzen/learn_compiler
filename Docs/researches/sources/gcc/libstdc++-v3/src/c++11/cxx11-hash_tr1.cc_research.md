# Research: sources/gcc/libstdc++-v3/src/c++11/cxx11-hash_tr1.cc

## Purpose
This file defines `std::tr1::hash` specializations for new-ABI `std::string` and `std::wstring`. It exists to keep TR1 hashing usable when libstdc++ is built with dual string ABIs.

## Important APIs/Data Structures
The concrete functions are `hash<string>::operator()(string)`, `hash<const string&>::operator()(const string&)`, and the corresponding `wstring` specializations when `_GLIBCXX_USE_WCHAR_T` is enabled. All of them delegate to `_Fnv_hash::hash` over raw character storage.

## Control Flow
Each specialization is a straight-line wrapper: get `data()`, compute byte length, and call `_Fnv_hash::hash`. The only variation is multiplying `wstring` length by `sizeof(wchar_t)` so the hash covers bytes rather than element count.

## Dependencies
The file forces `_GLIBCXX_USE_CXX11_ABI 1`, includes `<string>` and `<tr1/functional>`, and refuses to compile without dual-ABI support. The hashing primitive comes from TR1 support internals, not from code in this file.

## Integration Points
These definitions supply exported TR1 hash symbols for containers or user code instantiated with new-ABI strings. They bridge an older API surface onto the modern string implementation.

## Risks
Passing `string` by value in one overload means an extra copy at the call boundary, but that is an ABI-level signature choice, not a logic bug. The larger risk is inconsistency with other string-hash definitions if ABI selection is wrong.

## Test/Build Signals
Builds require dual ABI and, for wide-string coverage, `_GLIBCXX_USE_WCHAR_T`. Link tests for TR1 unordered containers keyed by `string` or `wstring` are the clearest signal that these symbols were emitted correctly.
