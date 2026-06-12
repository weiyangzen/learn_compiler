# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/assign.pass.cpp

Purpose: tests the defaulted copy assignment operator for `std::mdspan`, including noexcept and trivial assignment propagation from handle, mapping, and accessor members.

Important APIs/data structures: `std::mdspan`, `std::default_accessor`, `checked_accessor`, `ElementPool`, `layout_wrapping_integral`, `construct_mapping`, `std::is_trivially_assignable_v`, and `std::copyable`.

Control flow: `test_mdspan_types` builds two identical mdspans, copy-assigns one from the other, verifies observers preserve handle, mapping, accessor, and extents, then asserts the trivial assignment formula. `mixin_extents`, `mixin_layout`, and `mixin_accessor` multiply coverage across element types, layouts, and extents. The `checked_accessor<const double>` assignment is skipped at runtime to avoid a deprecated-copy warning while preserving trait checks.

Dependencies: includes `<mdspan>`, `<cassert>`, `<concepts>`, `<type_traits>`, `test_macros.h`, `../MinimalElementType.h`, `../CustomTestLayouts.h`, and `CustomTestAccessors.h`.

Integration points: confirms mdspan's generated assignment remains compatible with custom layouts/accessors and preserves value semantics expected by generic code.

Risks: the warning workaround means one accessor specialization is not directly assigned in the same way as the others. Equality assertions are conditional on member comparability.

Test/build signals: unsupported before C++23. Runs at runtime and under `static_assert(test())`.
