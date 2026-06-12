# Research: sources/llvm-project/libcxx/test/std/containers/views/mdspan/mdspan/mapping.verify.cpp

Purpose: negative compile test for mdspan `LayoutPolicy` validation. It catches the common error of passing a layout mapping type instead of a layout policy.

Important APIs/data structures: `std::mdspan`, `std::extents`, `std::layout_left::mapping`, and expected diagnostic annotations.

Control flow: `not_layout_policy()` instantiates `std::mdspan<int, std::extents<int>, std::layout_left::mapping<std::extents<int>>>`, which should fail because the third template parameter must be a layout policy with a nested `mapping` template, not a mapping instance type.

Dependencies: includes `<mdspan>` and uses the libc++ verify harness.

Integration points: protects mdspan template parameter validation and improves diagnostics for a likely user mistake.

Risks: diagnostic matching can break when implementation wording changes. This does not test semantic invalidity of a policy-shaped but bad custom layout.

Test/build signals: unsupported before C++23. Expected result is compile failure matching `expected-error`.
