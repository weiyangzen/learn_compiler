# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/ctor.copy.pass.cpp

Purpose: tests the defaulted copy constructor for `std::mdspan`, including noexcept and trivially copyable propagation from the handle, mapping, and accessor.

Important APIs/data structures: `std::mdspan`, `std::default_accessor`, `checked_accessor`, `ElementPool`, `layout_wrapping_integral`, `construct_mapping`, `std::is_trivially_copyable_v`, and equality-comparable checks.

Control flow: `test_mdspan_types` constructs an original mdspan, copy-constructs a second, verifies observer values, and asserts the noexcept and trivial-copyable formulas. Mixins cover standard/custom layouts, static/dynamic extents, and default/custom accessors across multiple element types.

Dependencies: includes `<mdspan>`, `<cassert>`, `<concepts>`, `<type_traits>`, `test_macros.h`, `../MinimalElementType.h`, `../CustomTestLayouts.h`, and `CustomTestAccessors.h`.

Integration points: validates mdspan remains cheap and value-semantic when its components are copyable, a key property for views.

Risks: observer equality is conditional on comparability, so some custom handle/accessor state is only indirectly checked. The test does not inspect ABI layout.

Test/build signals: unsupported before C++23. Runs at runtime and in constant evaluation.
