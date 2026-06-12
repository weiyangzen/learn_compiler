# Research: sources/gcc/libstdc++-v3/include/bits/range_access.h

## Purpose
This internal `<iterator>` support header centralizes the non-member range access helpers that power generic iteration code in libstdc++. It provides `begin`/`end` for containers and arrays, extends that surface with `cbegin`/`cend`, reverse-iterator accessors, and conditionally exposes the C++17/C++20 convenience APIs `size`, `empty`, `data`, and `ssize`.

## Important APIs/data structures
- `std::begin` / `std::end` overload sets for mutable containers, const containers, and built-in arrays.
- Forward declarations for `begin`/`end` on `std::valarray`, so later `cbegin`/`cend` dispatch can find those overloads.
- `std::cbegin`, `std::cend`, `std::crbegin`, `std::crend` wrappers, which normalize access through the primary non-member functions.
- `std::rbegin` / `std::rend` overload sets for containers, arrays, and `initializer_list`, built on `reverse_iterator`.
- C++17 non-member container access helpers guarded by `__glibcxx_nonmember_container_access`:
  - `std::size`
  - `std::empty`
  - `std::data`
- C++20 signed-size helper guarded by `__glibcxx_ssize`:
  - `std::ssize`, returning `common_type_t<ptrdiff_t, make_signed_t<decltype(cont.size())>>`
- Supporting types are entirely standard-library types from dependencies rather than custom structs: `initializer_list`, `reverse_iterator`, `common_type_t`, `make_signed_t`, and `ptrdiff_t`.

## Control flow
- The whole header is gated on `__cplusplus >= 201103L`; earlier language modes do not see any of these helpers.
- Basic iteration helpers use overload resolution to split between:
  - member calls such as `__cont.begin()` / `__cont.end()`,
  - raw arrays, where `begin` returns the first element pointer and `end` returns `__arr + _Nm`.
- In C++14 mode and later, const wrappers call back through `std::begin`, `std::end`, `std::rbegin`, and `std::rend` instead of reimplementing traversal logic, which keeps ADL-visible overloads consistent.
- Reverse access helpers branch by source category:
  - containers forward to `rbegin()` / `rend()` members,
  - arrays construct `reverse_iterator<_Tp*>` directly from pointer endpoints,
  - `initializer_list` reverse iterators wrap `begin()` / `end()` pointers.
- Under `__glibcxx_nonmember_container_access`, the C++17 helpers dispatch similarly:
  - containers call member functions `size()`, `empty()`, and `data()`,
  - arrays use compile-time constants or direct pointer decay,
  - `initializer_list` gets specialized `empty` and `data`.
- Under `__glibcxx_ssize`, `ssize(container)` explicitly converts the unsigned or implementation-defined result of `size()` to a signed common type, while the array overload preserves the compile-time extent as `ptrdiff_t`.

## Dependencies
- Direct includes:
  - `<initializer_list>`
  - `<type_traits>`
  - `<bits/stl_iterator.h>`
- Member-based overloads depend on user/container types exposing `begin`, `end`, `rbegin`, `rend`, `size`, `empty`, and `data` with matching exception specifications.
- Macro-controlled feature exposure depends on libstdc++ configuration macros such as `__glibcxx_nonmember_container_access` and `__glibcxx_ssize`.

## Integration points
- Public headers like `<iterator>` surface these definitions to user code; generic algorithms and range-for desugaring depend on them indirectly.
- The overload sets are designed to cooperate with ADL and the standard container interfaces, so custom containers can integrate by providing the expected member functions.
- `valarray` integration is intentionally forward-declared here so const helper wrappers resolve correctly without including the full `valarray` definition.
- `size`, `empty`, `data`, and `ssize` provide the standardized bridge from container-like types to algorithms that need cardinality or contiguous-storage access without depending on concrete container classes.

## Risks
- The header is entirely overload-driven, so small signature or `noexcept` changes can alter overload resolution and break previously valid generic code.
- It assumes container member APIs exist when selected; types relying on free-function-only customization are not handled here beyond standard ADL paths used by the wrapper forms.
- Feature-macro gating means the visible API surface changes by language mode and library configuration, so behavior can differ between builds.
- `ssize` performs signed conversion from `size()`, which is correct by standard intent but still depends on the destination common type being wide enough for the container’s reported size.

## Test/build signals
- Build visibility is explicitly stratified by language version:
  - C++11 enables `begin`/`end`.
  - C++14 enables `cbegin`/`cend` and reverse-iterator helpers.
  - C++17 enables `size`, `empty`, and `data` when `__glibcxx_nonmember_container_access` is defined.
  - C++20 enables `ssize` when `__glibcxx_ssize` is defined.
- Most functions are `constexpr`, `inline`, `[[nodiscard]]`, and conditionally `noexcept`, signaling that libstdc++ expects these helpers to be zero-overhead wrappers suitable for compile-time evaluation where possible.
- The header contains no runtime validation, so practical verification depends on compile-time coverage across container, array, `initializer_list`, and `valarray` call sites in the library test suite.
