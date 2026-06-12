# Research: sources/llvm-project/libcxx/test/std/containers/views/views.span/span.elem/at.pass.cpp

Purpose: tests C++26 `std::span::at` checked element access for static and dynamic extents, including exception behavior for out-of-range indices.

Important APIs/data structures: `std::span`, `std::array`, `std::vector`, `std::out_of_range`, `std::numeric_limits`, `std::same_as`, and `LIBCPP_ASSERT` for libc++ exception message checks.

Control flow: `testSpanAt` checks non-const and const `at(index)` return the expected reference type and value. `test()` covers in-range access for static and dynamic spans. `test_exceptions()` tries maximum index, `size()`, and empty-span index cases and expects `std::out_of_range` when exceptions are enabled.

Dependencies: includes `<span>`, `<array>`, `<vector>`, `<cassert>`, `<concepts>`, `<limits>`, `<stdexcept>`, `<string>`, `<tuple>`, `<utility>`, and `test_macros.h`.

Integration points: adds bounds-checked access to span's element API and complements unchecked `operator[]`, `front`, and `back` tests.

Risks: exception-message assertions are libc++-specific and guarded by `LIBCPP_ASSERT`. Exception tests are skipped when exceptions are disabled.

Test/build signals: unsupported before C++26. Runtime, constexpr in-range access, and exception checks are used.
