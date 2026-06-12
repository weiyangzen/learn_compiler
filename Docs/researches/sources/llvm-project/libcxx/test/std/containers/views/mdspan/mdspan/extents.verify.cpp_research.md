# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/extents.verify.cpp

Purpose: negative compile test confirming that mdspan's `Extents` template argument must be a specialization of `std::extents`.

Important APIs/data structures: `std::mdspan`, `std::extents`, and lit `expected-error` annotations.

Control flow: `not_extents()` attempts to instantiate `std::mdspan<int, int>`, expecting a static assertion about the invalid `Extents` parameter.

Dependencies: includes `<mdspan>` and relies on the verify test harness.

Integration points: catches misuse at the mdspan type boundary before layout mapping and accessor machinery are instantiated.

Risks: coverage is intentionally minimal and diagnostic-string-sensitive. More detailed extents compatibility behavior appears in constructor/conversion tests.

Test/build signals: unsupported before C++23. The expected result is a compile-time diagnostic.
