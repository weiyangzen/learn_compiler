# Research: sources/gcc/libstdc++-v3/src/c++11/cow-wstring-inst.cc

## Purpose
This file reuses the general string-instantiation unit to emit old-ABI `std::wstring` symbols for dual-ABI builds. It exists only when wide-character support is enabled.

## Important APIs/Data Structures
The file defines `C` as `wchar_t` and includes `string-inst.cc`, which performs the actual `basic_string<wchar_t>` and helper instantiations. Its effective data structure is therefore the old-ABI `basic_string<wchar_t>`.

## Control Flow
There is no runtime behavior. Preprocessor selection first checks `_GLIBCXX_USE_WCHAR_T`, then forces `_GLIBCXX_USE_CXX11_ABI` to `0`, includes the shared instantiation body, and finally rejects non-dual-ABI builds with `#error`.

## Dependencies
It depends on `<bits/c++config.h>` for configuration macros and on `string-inst.cc` for the actual template definitions. The entire translation unit is a configuration wrapper around that shared implementation.

## Integration Points
The file exports the legacy wide-string instantiation set used by code that still links against COW `wstring` symbols. It mirrors the char-based string support and feeds any locale or stream components expecting those symbols.

## Risks
The main risk is accidental compilation in the wrong ABI mode or on targets without `wchar_t` support. Because the implementation is delegated, any change in `string-inst.cc` affects this file transitively.

## Test/Build Signals
Successful builds need `_GLIBCXX_USE_WCHAR_T` and `_GLIBCXX_USE_DUAL_ABI`. Link tests covering old-ABI `wstring` construction and concatenation are the clearest confirmation that the emitted instantiations are present.
