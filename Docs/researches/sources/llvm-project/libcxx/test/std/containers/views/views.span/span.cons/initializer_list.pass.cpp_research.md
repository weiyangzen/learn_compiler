# Research: sources/llvm-project/libcxx/test/std/containers/views/views.span/span.cons/initializer_list.pass.cpp

Purpose: tests span construction from braced initializer forms and P2447R4 Annex C examples under the reverted behavior noted by the source comments.

Important APIs/data structures: `std::span`, braced array/list initialization, `std::any`, `Sink`, and helper functions accepting span parameters.

Control flow: `test()` creates a stack array and calls functions with braced span arguments such as `{a}` and `{a, a + 10}`. `test_P2447R4_annex_c_examples()` checks the documented examples involving `void*` and `std::any`. `main` runs constexpr and runtime portions.

Dependencies: includes `<span>`, `<any>`, `<cassert>`, `<cstddef>`, `test_convertible.h`, and `test_macros.h`.

Integration points: captures subtle overload-resolution behavior for initializer-list-like syntax, where span constructors can interact with pointer/count and pointer/sentinel forms.

Risks: the file intentionally tracks standard-paper churn; behavior may need revisiting if the standard changes again. Some forms can create short-lived views, so the test only checks immediate size.

Test/build signals: unsupported before C++20. Constexpr and runtime assertions must pass.
