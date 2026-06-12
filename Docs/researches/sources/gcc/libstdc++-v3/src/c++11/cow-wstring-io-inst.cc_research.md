# Research: sources/gcc/libstdc++-v3/src/c++11/cow-wstring-io-inst.cc

## Purpose
This file emits the wide-character stream operators and `getline` overloads for legacy copy-on-write `std::wstring`. It is the wide-string analogue of `cow-string-io-inst.cc`.

## Important APIs/Data Structures
The instantiated symbols are `operator>>(basic_istream<wchar_t>&, wstring&)`, `operator<<(basic_ostream<wchar_t>&, const wstring&)`, and both `getline` overloads for `wstring`. Wide-character support is gated by `_GLIBCXX_USE_WCHAR_T`, and old-ABI selection is forced with `_GLIBCXX_USE_CXX11_ABI 0`.

## Control Flow
There is no runtime control flow. The only branching is preprocessor-level: if wide characters are disabled the file contributes nothing, and if dual ABI is disabled it hard-fails the build.

## Dependencies
It includes `<ostream>`, `<istream>`, and `<bits/c++config.h>`. The actual operator templates come from the standard headers; this unit only asks the compiler to instantiate them for old-ABI `wstring`.

## Integration Points
These symbols are needed by stream code linking against classic `wstring` objects in a dual-ABI libstdc++. They complement the generic wide-string instantiations and keep the old ABI usable for text I/O.

## Risks
Like the char variant, the primary failure mode is ABI configuration mismatch leading to missing or duplicate exported symbols. There is also a target-configuration dependency on `_GLIBCXX_USE_WCHAR_T`.

## Test/Build Signals
The build should only succeed under dual ABI with wide-character support enabled. Link and runtime tests using extraction, insertion, and `getline` on old-ABI `wstring` are the relevant verification signals.
