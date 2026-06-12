# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/ctor.dh_map.pass.cpp

Purpose: tests mdspan construction from a data handle and a mapping object, with the accessor value-initialized by the constructor.

Important APIs/data structures: `std::mdspan`, layout `mapping_type`, `std::default_accessor`, `checked_accessor`, `move_counted_handle`, `ElementPool`, and `construct_mapping`.

Control flow: `test_mdspan_types` checks whether the accessor is default-constructible. If so, it constructs `MDS m = {handle, map}`, verifies exactly one move for move-counted handles, and compares extents, handle, mapping, and default accessor. Otherwise it asserts the constructor is unavailable. Additional static assertions reject wrong mapping rank, wrong extents type, and wrong handle type.

Dependencies: includes `<mdspan>`, `<cassert>`, `<concepts>`, `<type_traits>`, `test_macros.h`, `../MinimalElementType.h`, `../CustomTestLayouts.h`, and `CustomTestAccessors.h`.

Integration points: verifies a core constructor used when callers already have a layout mapping object.

Risks: construction preconditions about accessible storage are not validated through element access. Equality checks are conditional on member comparability.

Test/build signals: unsupported before C++23. The test is both runtime and constexpr.
