# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/swap.pass.cpp

Purpose: verifies `std::mdspan::swap` exchanges data handle, mapping, and accessor state and satisfies noexcept expectations.

Important APIs/data structures: `std::mdspan`, `std::swap`, `std::default_accessor`, `std::layout_left/right`, `std::layout_stride`, `std::extents`, and arrays used as backing storage.

Control flow: `test_swap` receives two mdspans, records their observable state, calls member `swap`, and asserts each mdspan now observes the other's previous handle, mapping, accessor, and extents. `test()` instantiates representative mdspans with different layouts and extents.

Dependencies: includes `<mdspan>`, `<array>`, `<cassert>`, `<type_traits>`, and `test_macros.h`.

Integration points: swap is required for mdspan's view semantics and generic algorithms. It also supports the broader property that mdspan specializations are nothrow swappable when components permit.

Risks: custom nontrivial accessors and mappings are not deeply covered here compared with constructor/property tests. Equality checks require comparable component types.

Test/build signals: unsupported before C++23. Runs at runtime and in constant evaluation.
