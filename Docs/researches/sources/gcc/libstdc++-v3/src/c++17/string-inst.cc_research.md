# Research: sources/gcc/libstdc++-v3/src/c++17/string-inst.cc

## Purpose
Provides explicit template instantiations for selected C++17 `std::basic_string` and `string_view` interoperability features under the new SSO string ABI.

## Important APIs/Data Structures
- Explicit instantiations for `basic_string<char>`:
  `basic_string(__sv_wrapper, allocator_type const&)`,
  `__sv_wrapper::__sv_wrapper(string_view)`,
  `_S_to_string_view`,
  conversion operator to `string_view`,
  and mutable `data()`.
- Equivalent `wchar_t` instantiations under `_GLIBCXX_USE_WCHAR_T`.

## Control Flow
There is no runtime logic. The file only forces code generation for specific templates so those symbols are emitted in the library instead of every user translation unit.

## Dependencies
- Includes `<string>`.
- Defaults `_GLIBCXX_USE_CXX11_ABI` to `1` unless already overridden by an includer.

## Integration Points
This unit is part of libstdc++’s explicit-instantiation strategy. It reduces duplicate template emission and centralizes ABI-sensitive string/view bridge symbols for the C++17 library build.

## Risks
- ABI selection is critical; compiling it with the wrong `_GLIBCXX_USE_CXX11_ABI` setting would emit incompatible symbols.
- It only instantiates a narrow subset of methods, so new exported string/view members require coordinated updates.

## Test/Build Signals
- The file is build-time only and emits no behavior by itself.
- `_GLIBCXX_USE_WCHAR_T` and `_GLIBCXX_USE_CXX11_ABI` act as the main configuration gates.
