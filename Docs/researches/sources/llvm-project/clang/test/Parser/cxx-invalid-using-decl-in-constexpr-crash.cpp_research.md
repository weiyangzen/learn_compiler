# Research: sources/llvm-project/clang/test/Parser/cxx-invalid-using-decl-in-constexpr-crash.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-invalid-using-decl-in-constexpr-crash.cpp`
- Purpose: crash regression for malformed `using` alias inside `constexpr` function.
- Key items: `using TT = struct T[;`.
- Role / risks / notes: tiny parser-resilience test around alias declarations in block scope.
