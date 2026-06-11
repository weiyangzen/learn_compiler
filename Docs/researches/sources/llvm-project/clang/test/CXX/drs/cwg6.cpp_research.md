# Research: sources/llvm-project/clang/test/CXX/drs/cwg6.cpp

Source group: `group-005095-46f833d3a5a8`
Grouped report: `Docs/researches/groups/group-005095-46f833d3a5a8_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg6.cpp`
Purpose: codegen and constexpr test for CWG6 around copy elision versus required parameter copies.

Important symbols/configuration: in C++11+, `Counter` counts copies through constexpr pass-by-value chains and `static_assert`s expected counts. Runtime part defines `A` with noexcept special members, inline `f(A)`, and `call()` passing an lvalue by value.

Dependencies/integration: mixes constexpr Sema with IR/FileCheck. The IR check explicitly requires a copy-ctor call before invoking `f`, documenting that Clang does not apply the proposed optimization to by-value parameter passing here.

Risks/study notes: subtle because the file intentionally distinguishes constexpr semantic copy counting from runtime codegen expectations. Useful study artifact for copy elision boundaries.
