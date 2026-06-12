# Research: sources/gcc/libstdc++-v3/src/c++20/string-inst.cc

## Purpose
Provides explicit instantiations for C++20 `std::basic_string` convenience APIs such as default construction and `starts_with` / `ends_with`.

## Important APIs/Data Structures
- `basic_string<char>::basic_string() noexcept`
- `starts_with` overloads for `string_view`, `char`, and `const char*`
- `ends_with` overloads for the same parameter set
- Matching `wchar_t` instantiations under `_GLIBCXX_USE_WCHAR_T`

## Control Flow
No runtime control flow exists. The file solely emits template definitions into the library.

## Dependencies
- Includes `<string>`.
- Defaults `_GLIBCXX_USE_CXX11_ABI` to `1` unless overridden by a wrapper like `cow-string-inst.cc`.

## Integration Points
This is the C++20 counterpart to the C++17 string instantiation unit, focused on newly standardized string convenience members. It is also reused by `cow-string-inst.cc` to emit the old-ABI variant.

## Risks
- ABI mode must be controlled carefully because the same source is compiled in both new-ABI and old-ABI contexts.
- As the C++20 string surface grows, the explicit-instantiation list can become stale.

## Test/Build Signals
- `Makefile.am` and `Makefile.in` include it only when extern-template support is enabled.
- `cow-string-inst.cc` explicitly depends on this file for dual-ABI builds.
