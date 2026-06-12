# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/properties.pass.cpp

Purpose: tests mdspan observers, layout property forwarding, size/empty calculations, and required regular/move/swappable traits.

Important APIs/data structures: `std::mdspan`, `std::extents`, `std::default_accessor`, layout mappings, `ElementPool`, `MinimalElementType`, `ASSERT_SAME_TYPE`, `ASSERT_NOEXCEPT`, and concepts/type traits such as `std::copyable` and `std::is_nothrow_swappable_v`.

Control flow: `test_mdspan_types` constructs an mdspan and verifies `data_handle`, `extents`, `rank`, `rank_dynamic`, `static_extent`, `extent`, `size`, `empty`, `mapping`, `is_[always_]unique`, `is_[always_]exhaustive`, `is_[always_]strided`, `stride`, and `accessor`. Mixins cover layouts, extents, and element types.

Dependencies: includes `<mdspan>`, `<cassert>`, `<concepts>`, `<type_traits>`, `test_macros.h`, `../MinimalElementType.h`, and `../CustomTestLayouts.h`.

Integration points: validates mdspan's public observer API and its delegation to extents and mapping objects. It also covers LWG-4021 noexcept behavior for static `is_always_*` observers.

Risks: properties are checked against mapping methods, so a mapping bug and mdspan forwarding bug could theoretically mask each other. Element access is not part of this file.

Test/build signals: unsupported before C++23. Runtime and compile-time test paths must pass.
