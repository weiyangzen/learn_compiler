# Research: sources/gcc/libstdc++-v3/src/c++11/wlocale-inst.cc

## Purpose
Acts as an explicit-instantiation wrapper for wide-character locale support under the old copy-on-write `std::wstring` ABI. It exists to force compilation of the shared locale implementation for `wchar_t` with `_GLIBCXX_USE_CXX11_ABI` disabled.

## Important APIs/Data Structures
- `_GLIBCXX_USE_CXX11_ABI 0`: compile-time ABI selector forcing the legacy string ABI.
- `#define C wchar_t` followed by `#include "locale-inst.cc"`: macro-based inclusion pattern used by libstdc++ instantiation units to specialize a common implementation file for a specific character type.

## Control Flow
- There is no runtime control flow in this file itself.
- At compile time, if `_GLIBCXX_USE_WCHAR_T` is defined, the file sets `C` to `wchar_t` and textually includes `locale-inst.cc`, causing that source to emit the explicit locale facet/template instantiations for wide characters in the legacy ABI configuration.
- If `wchar_t` support is disabled, the file compiles to an effectively empty translation unit.

## Dependencies
- Includes `<bits/c++config.h>` to obtain ABI and target feature configuration.
- Depends entirely on `locale-inst.cc` for the actual instantiated symbols.
- Controlled by `_GLIBCXX_USE_WCHAR_T`.

## Integration Points
- Part of libstdc++'s dual-ABI strategy: the same locale machinery is built once for new-ABI strings and, where needed, again for old-ABI wide strings.
- Consumed indirectly by any code that links against wide-character locale facets implemented out of line.

## Risks
- Because it is a wrapper, its correctness depends on the included `locale-inst.cc` honoring the `C` macro contract and ABI macro state.
- ABI mismatches are the main risk: changing the ABI macro or include order would silently emit the wrong symbol set.
- Empty-on-target behavior when `_GLIBCXX_USE_WCHAR_T` is off means build expectations must already account for optional wide-character support.

## Test/Build Signals
- This file is primarily a build artifact generator, so the main signal is successful emission of the expected instantiated wide-locale symbols during library build/link.
- `_GLIBCXX_USE_WCHAR_T` and `_GLIBCXX_USE_CXX11_ABI` determine whether and how it contributes objects.
- Wide-locale tests validate the downstream symbols rather than any logic local to this wrapper.
