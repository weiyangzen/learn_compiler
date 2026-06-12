# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/conversion.pass.cpp

Purpose: validates converting construction between different `std::mdspan` specializations. It covers element constness, extents compatibility, layout mapping conversion, accessor conversion, handle conversion, and explicit versus implicit construction.

Important APIs/data structures: `std::mdspan`, `std::extents`, `std::dextents`, `std::layout_left`, `std::layout_right`, `std::layout_stride`, `checked_accessor`, `conv_test_accessor_*`, `convertible_accessor_but_not_handle`, custom layouts, and type traits such as `std::is_constructible_v` and `std::is_convertible_v`.

Control flow: helpers construct source mdspans and target mdspans under expected convertibility conditions, compare extents/mapping/accessor/handle preservation, and use static assertions for rejected conversions. The test matrix varies index types, dynamic/static extents, layout policies, accessor policies, and cv-qualified element types.

Dependencies: includes `<mdspan>`, `<array>`, `<cassert>`, `<concepts>`, `<type_traits>`, `test_macros.h`, `../MinimalElementType.h`, `../CustomTestLayouts.h`, and `CustomTestAccessors.h`.

Integration points: exercises one of mdspan's most contract-heavy constructors and ensures conversions compose correctly across layout and accessor layers.

Risks: the matrix is broad but still finite; it focuses on compile-time constructibility and observer equality, not lifetime safety of the referenced data. Custom accessor scaffolding can make failures verbose.

Test/build signals: unsupported before C++23. Successful build requires both runtime tests and constant evaluation through `static_assert`.
