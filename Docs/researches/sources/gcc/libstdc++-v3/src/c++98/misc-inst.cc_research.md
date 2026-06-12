# Research: sources/gcc/libstdc++-v3/src/c++98/misc-inst.cc

## Purpose
This file emits C++98-specific explicit instantiations for string members that are not instantiated by the newer C++11-based string instantiation unit, and it re-exposes `__verify_grouping` for the new string ABI.

## Important APIs/Data Structures
- Explicit instantiations of `string::erase`, `insert`, and multiple `replace` overloads taking non-const iterators
- Optional wide-string equivalents
- `__verify_grouping(const char*, size_t, const string&)`
- Forward declaration of `__verify_grouping_impl(...)`

## Control Flow
There is no runtime-heavy logic except for the small `__verify_grouping` wrapper, which forwards the `string` buffer and size to `__verify_grouping_impl`. The rest of the file is explicit template instantiation gated by `_GLIBCXX_USE_CXX11_ABI`.

## Dependencies
- Must be compiled as C++98 (`#if __cplusplus != 199711L`)
- `_GLIBCXX_USE_CXX11_ABI 1`
- `<string>`, `<istream>`, `<ostream>`
- `__verify_grouping_impl` defined in `locale_facets.cc`

## Integration Points
- Bridges gaps between C++98 API surface and newer string-instantiation source files.
- Keeps `__verify_grouping` available for the new ABI while delegating the actual algorithm to `locale_facets.cc`.

## Risks
- The file comment notes that the `__verify_grouping` wrapper “doesn't belong in an -inst.cc file,” which is a maintenance smell.
- ABI partitioning is deliberate and easy to break if signatures drift.

## Test/Build Signals
- Compile-time enforcement of C++98 mode is explicit.
- Validation should ensure the named iterator-based string members link correctly in C++98 mode and that grouping verification still resolves for new-ABI strings.
