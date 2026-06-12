# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/ctor.dh_span.pass.cpp

Purpose: tests mdspan construction from a data handle and a `std::span` of extents. It mirrors the array constructor while exercising span-specific overload participation and dynamic source storage.

Important APIs/data structures: `std::mdspan`, `std::span`, `std::extents`, `checked_accessor`, `ElementPool`, `construct_mapping`, and helper functions that create span-backed dimension lists.

Control flow: helpers turn mapping extents into an index sequence and a span-compatible extent list, then construct mdspan when mapping and accessor constraints hold. The test verifies moved handle behavior, constructed extents, default accessor state, and negative constructibility for wrong span sizes, wrong mapping type, and wrong handle type.

Dependencies: includes `<mdspan>`, `<span>`, `<array>`, `<cassert>`, `<concepts>`, `<type_traits>`, `test_macros.h`, `../MinimalElementType.h`, `../CustomTestLayouts.h`, and `CustomTestAccessors.h`.

Integration points: ensures mdspan can be initialized from range-like extent storage without losing constraint checks present in the array and extents constructors.

Risks: span lifetime is local to construction and safe in the test, but the test does not model caller lifetime mistakes. It checks construction state, not element access.

Test/build signals: unsupported before C++23. Runtime and `static_assert` execution are used.
