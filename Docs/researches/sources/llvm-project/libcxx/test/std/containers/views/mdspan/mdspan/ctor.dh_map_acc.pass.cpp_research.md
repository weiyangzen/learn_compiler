# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/ctor.dh_map_acc.pass.cpp

Purpose: tests mdspan construction from a data handle, mapping object, and explicit accessor object.

Important APIs/data structures: `std::mdspan`, mapping policies, `std::default_accessor`, `checked_accessor`, `move_counted_handle`, `ElementPool`, and `construct_mapping`.

Control flow: `test_mdspan_types` constructs `MDS m = {handle, map, acc}`, verifies move behavior for custom handles, checks extents, handle, mapping, and accessor preservation, and asserts the constructor is not `noexcept` in libc++'s tested configuration. Negative static assertions reject incompatible mapping and handle types. Mixins cover standard/custom layouts and several extents.

Dependencies: includes `<mdspan>`, `<cassert>`, `<concepts>`, `<type_traits>`, `test_macros.h`, `../MinimalElementType.h`, `../CustomTestLayouts.h`, and `CustomTestAccessors.h`.

Integration points: covers the most explicit mdspan constructor path and is the baseline for tests that need non-default accessors.

Risks: it does not dereference through the accessor after construction, so accessor `access` behavior is covered elsewhere. The noexcept assertion is implementation-oriented via `LIBCPP_STATIC_ASSERT`.

Test/build signals: unsupported before C++23. Runs in runtime and constant-evaluated modes.
