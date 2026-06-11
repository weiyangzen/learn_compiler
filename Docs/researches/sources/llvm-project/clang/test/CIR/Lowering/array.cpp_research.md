# Research: sources/llvm-project/clang/test/CIR/Lowering/array.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/Lowering/array.cpp`
Purpose: verifies ClangIR-to-LLVM lowering for global and local arrays, nested arrays, partial initializers, pointer arrays, and array-typed parameters. Important symbols: globals `a`..`f`, `b/bb`, functions `func`..`func9`, and private constant initializer blobs used with `llvm.memcpy`. Dependencies/integration: exercises constant emission, aggregate layout, GEP indexing, and parameter decay to pointers. Risks/study notes: comments/checks expose current lowering strategy choices such as memcpy from private constants and special packed form for partially-initialized globals.
