# Research: sources/llvm-project/libcxx/test/std/containers/views/views.span/span.elem/data.pass.cpp

Purpose: tests `std::span::data()` for dynamic and static extents.

Important APIs/data structures: `std::span`, `ASSERT_SAME_TYPE`, `ASSERT_NOEXCEPT`, built-in arrays, `std::string`, and representative element types.

Control flow: helpers verify `data()` returns the expected pointer type, is `noexcept`, and equals the original source pointer for empty and non-empty spans. `main` covers const and mutable arrays, static/dynamic extents, string elements, and simple class elements.

Dependencies: includes `<span>`, `<cassert>`, `<string>`, and `test_macros.h`.

Integration points: `data()` is the bridge from span view metadata back to raw contiguous storage and is used by many algorithms and constructors.

Risks: does not validate lifetime of the pointed-to storage. It checks pointer identity, not element values.

Test/build signals: unsupported before C++20. Runtime and constexpr paths are expected.
