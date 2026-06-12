# Research: sources/llvm-project/libcxx/test/std/containers/views/views.span/span.elem/back.pass.cpp

Purpose: tests `std::span::back()` for dynamic and static extents.

Important APIs/data structures: `std::span`, `std::addressof`, `LIBCPP_ASSERT`, built-in arrays, `std::string`, and a simple class type `A`.

Control flow: constexpr and runtime helpers check `back()` is `noexcept` and returns the element at `data() + size() - 1`. `main` applies these checks to spans over const arrays, mutable arrays, strings, class types, and fixed/dynamic extents. A guarded empty-span helper avoids violating the precondition.

Dependencies: includes `<span>`, `<cassert>`, `<string>`, and `test_macros.h`.

Integration points: verifies one of span's standard element observers and its address semantics.

Risks: empty span behavior is not invoked because `back()` has a non-empty precondition. The test focuses on addresses, not mutation through the returned reference.

Test/build signals: unsupported before C++20. Uses both `static_assert` and runtime assertions.
