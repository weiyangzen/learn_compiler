# Research: sources/llvm-project/clang/test/PCH/chain-openmp-threadprivate.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-openmp-threadprivate.cpp`
Purpose: chained-PCH test for `#pragma omp threadprivate(a)` on a global pointer defined in an earlier AST layer. Important symbols are `malloc`, `int *a = malloc(20);`, the threadprivate pragma, and `foo()` dereferencing `a`; checks differ for TLS and non-TLS lowering. Dependencies/integration: OpenMP global registration, threadprivate cached access, and codegen mode differences. Risk/study note: ABI/runtime behavior changes significantly with TLS setting, so both paths are covered.
