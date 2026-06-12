# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/layout_stride/is_exhaustive_corner_case.pass.cpp

Purpose: checks corner cases for `layout_stride::mapping::is_exhaustive()`, especially zero-sized dimensions and rank-zero mappings where the required span can be one even with no indices.

Important APIs/data structures: `std::layout_stride::mapping`, `std::extents`, `std::array`, `std::dynamic_extent`, and `assert`. The test pairs extents and strides with an expected exhaustiveness result.

Control flow: a templated helper constructs `layout_stride::mapping<E>` from an extent object and stride array, then asserts `is_exhaustive()` equals the expected value. `test()` enumerates static, dynamic, and mixed zero/nonzero extent cases, then `main` runs it both normally and in constant evaluation.

Dependencies: includes `<mdspan>`, `<array>`, `<cassert>`, and `test_macros.h`.

Integration points: supports the broader `properties.pass.cpp` coverage by targeting edge cases that are easy to miss in generic layout-property formulas.

Risks: only `is_exhaustive()` is under scrutiny; uniqueness, stridedness, and required span size are assumed correct for these examples. The test does not explore invalid strides because constructor preconditions exclude them.

Test/build signals: unsupported before C++23. Success requires runtime assertions and `static_assert(test())`.
