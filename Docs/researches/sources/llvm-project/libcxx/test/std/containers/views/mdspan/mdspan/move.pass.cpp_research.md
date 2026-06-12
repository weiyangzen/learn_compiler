# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/move.pass.cpp

Purpose: tests move assignment of `std::mdspan`, including noexcept behavior and moved-to observer state.

Important APIs/data structures: `std::mdspan`, `std::move`, `checked_accessor`, `move_counted_handle`, `ElementPool`, `construct_mapping`, and type traits for move assignability.

Control flow: the helper creates two mdspans, move-assigns one from the other, checks `noexcept`, and verifies extents, handle, mapping, and accessor values when comparable. Mixins repeat this across standard/custom layouts, default/custom accessors, and varied extents.

Dependencies: includes `<mdspan>`, `<cassert>`, `<concepts>`, `<type_traits>`, `test_macros.h`, `../MinimalElementType.h`, `../CustomTestLayouts.h`, and `CustomTestAccessors.h`.

Integration points: ensures mdspan's non-owning view type can be moved cheaply and predictably through assignment in generic code.

Risks: moved-from state is intentionally unspecified and not tested. Custom handle move counters only observe runtime moves, not constant-evaluated behavior.

Test/build signals: unsupported before C++23. Runs at runtime and in `static_assert`.
