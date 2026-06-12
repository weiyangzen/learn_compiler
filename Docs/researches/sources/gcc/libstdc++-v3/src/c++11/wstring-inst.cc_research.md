# Research: sources/gcc/libstdc++-v3/src/c++11/wstring-inst.cc

## Purpose
Provides an explicit-instantiation translation unit for `std::wstring`-related templates using the C++11 string ABI. It reuses the shared string instantiation source with `wchar_t` selected as the character type.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 1`: selects the modern small-string-optimized ABI.
- `#define C wchar_t` and `#include "string-inst.cc"`: instruct the shared instantiation source to emit `basic_string<wchar_t>` and related template symbols.

## Control Flow
- No runtime behavior is defined locally.
- Compile-time flow is:
  - force the C++11 ABI,
  - check `_GLIBCXX_USE_WCHAR_T`,
  - if enabled, include `string-inst.cc` with `C` bound to `wchar_t`.
- The included source is responsible for generating the actual explicit template instantiations.

## Dependencies
- `<bits/c++config.h>` for configuration macros.
- `string-inst.cc` for the concrete instantiation definitions.
- `_GLIBCXX_USE_WCHAR_T` as the feature gate for wide-string support.

## Integration Points
- Supplies out-of-line `basic_string<wchar_t>` symbols for the library build, reducing duplicate implicit instantiation in user code and other library objects.
- Fits into libstdc++'s ABI split: this file covers the new ABI wide string case, while other wrappers cover old-ABI or stream-specific instantiations.

## Risks
- The macro-based include pattern is fragile to refactoring because the included file depends on exact preprocessor state.
- ABI drift is the main compatibility risk; changing `_GLIBCXX_USE_CXX11_ABI` here would alter the exported symbol family.
- If `_GLIBCXX_USE_WCHAR_T` is disabled, expected link symbols disappear by design, so build scripts must treat wide-string support as optional.

## Test/Build Signals
- Successful build and symbol emission are the primary signals.
- Any tests using out-of-line `std::wstring` operations in the hosted library indirectly rely on the instantiations emitted here.
- The object is configuration-sensitive but behaviorless at runtime; failures would usually surface as compile or link issues, not test logic regressions.
