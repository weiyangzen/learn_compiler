# Research: sources/llvm-project/libcxx/test/std/containers/views/views.span/enable_borrowed_range.compile.pass.cpp

Purpose: compile-time test that `std::span` models a borrowed range for both dynamic and static extents.

Important APIs/data structures: `std::span`, `std::ranges::enable_borrowed_range`, `std::dynamic_extent`, and `static_assert`.

Control flow: `test()` contains static assertions checking that `enable_borrowed_range<std::span<int, 0>>`, `span<int, 42>`, and `span<int, dynamic_extent>` are true, while reference and const-qualified span types are not directly marked by the variable template.

Dependencies: includes `<span>` and `test_macros.h`; ranges support is reached through the standard library headers.

Integration points: ensures span integrates with C++ ranges algorithms that are allowed to return iterators from borrowed ranges.

Risks: narrow compile-only coverage; it does not exercise algorithm behavior using span. The property is binary and should remain stable unless ranges specialization changes.

Test/build signals: unsupported before C++20. Passing means the translation unit compiles.
