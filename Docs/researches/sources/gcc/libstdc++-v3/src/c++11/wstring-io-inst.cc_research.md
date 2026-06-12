# Research: sources/gcc/libstdc++-v3/src/c++11/wstring-io-inst.cc

## Purpose
Explicitly instantiates wide-string stream operators and `getline` overloads for the C++11 string ABI. This keeps common `std::wstring` I/O symbols in the library rather than relying on repeated implicit instantiation.

## Important APIs/Data Structures
- Explicit template instantiations for:
  - `operator>>(basic_istream<wchar_t>&, wstring&)`
  - `operator<<(basic_ostream<wchar_t>&, const wstring&)`
  - `getline(basic_istream<wchar_t>&, wstring&, wchar_t)`
  - `getline(basic_istream<wchar_t>&, wstring&)`
- `_GLIBCXX_USE_CXX11_ABI 1`: ensures the stream-facing `wstring` type matches the modern string ABI.

## Control Flow
- There is no original runtime algorithm here; the file only requests template emission.
- If `_GLIBCXX_USE_WCHAR_T` is enabled, the compiler instantiates the listed iostream/string templates in `namespace std`.
- If wide-character support is disabled, the file emits nothing meaningful.

## Dependencies
- Standard headers: `<string>`, `<istream>`, `<ostream>`.
- Libstdc++ configuration macros pulled transitively through those headers.
- `_GLIBCXX_USE_WCHAR_T` controls whether the instantiations are present.

## Integration Points
- Links together the string and iostream parts of libstdc++ by materializing the common wide-string extraction/insertion entry points.
- Complements `wstring-inst.cc`, which provides broader string template instantiations, by covering the stream-specific surface.

## Risks
- Symbol set is narrow but ABI-sensitive; changing the ABI macro or the namespace/versioning context would alter exported symbols.
- Because there is no local algorithm, most failures show up as missing or duplicate symbol problems rather than behavioral bugs.
- Conditional emission based on `_GLIBCXX_USE_WCHAR_T` can surprise downstream builds if wide support assumptions differ.

## Test/Build Signals
- Link success for programs using `std::wcin >> std::wstring`, `std::wcout << std::wstring`, or wide `getline` is the practical validation path.
- The file is a pure explicit-instantiation unit, so build-system correctness matters more than runtime tests local to this source.
- Hosted library configurations with wide-character tests exercise the emitted symbols indirectly.
