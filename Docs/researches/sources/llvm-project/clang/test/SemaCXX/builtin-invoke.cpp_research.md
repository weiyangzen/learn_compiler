# Research: sources/llvm-project/clang/test/SemaCXX/builtin-invoke.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-invoke.cpp`
Purpose: exercises `__builtin_invoke` as the compiler primitive behind `std::invoke`-style semantics. Important symbols: `Callable`, homemade `std::reference_wrapper`, `pointer_wrapper`, `ExplicitObjectParam`, `invocable`, `test`, and the final constexpr block. Dependencies/config: `%clang_cc1 -verify -fsyntax-only -std=c++23`, with local stand-ins for parts of `std`. Integration role: covers free functions, variadics, lambdas, member function pointers, member data pointers, access control in `reference_wrapper`, `nodiscard`, `noexcept`, and constant evaluation. Risks/study notes: very diagnostic-sensitive around invalid `reference_wrapper` specializations and “builtin functions must be directly called”.
