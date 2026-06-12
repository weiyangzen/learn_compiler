# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/ctor.dh_extents.pass.cpp

Purpose: tests mdspan construction from a data handle and an `extents_type` object. It validates constructor participation based on mapping constructibility and accessor default construction.

Important APIs/data structures: `std::mdspan`, `std::extents`, `std::layout_left`, `std::layout_right`, `layout_wrapping_integral`, `checked_accessor`, and move-counted handle scaffolding.

Control flow: `test_mdspan_types` builds `MDS` from `{handle, map.extents()}` when expected constraints are met, checks moved handle counts, extents, default accessor state, and noexcept expectations. Negative static assertions cover rank/type mismatches, wrong mapping type, and wrong handle type. Mixins exercise many extents and layout policies.

Dependencies: includes `<mdspan>`, `<cassert>`, `<concepts>`, `<type_traits>`, `test_macros.h`, `../MinimalElementType.h`, `../CustomTestLayouts.h`, and `CustomTestAccessors.h`.

Integration points: verifies the constructor path that builds `mapping_type` internally from extents and default-initializes the accessor.

Risks: custom layout mapping behavior drives some expected failures, so changes in `CustomTestLayouts.h` may shift coverage. Storage accessibility is not tested directly.

Test/build signals: unsupported before C++23. Runtime assertions and constant evaluation both execute.
