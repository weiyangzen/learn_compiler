# Research: sources/llvm-project/clang/test/OpenMP/parallel_proc_bind_primary_codegen.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_proc_bind_primary_codegen.cpp`
- Purpose: IR regression for OpenMP 5.1+ `proc_bind(primary)` lowering.
- Important symbols/configuration: both `main()` and `tmain<T>()` use `proc_bind(primary)`, and FileCheck expects `__kmpc_push_proc_bind(..., 5)` before the fork.
- Dependencies: OpenMP runtime proc-bind API plus Clang’s numeric encoding for the `primary` policy. `-fopenmp-simd` must emit no runtime calls.
- Integration role: isolates the newer `primary` mode from the older `master`/`close`/`spread` tests, making version-specific lowering easy to validate.
- Risks: like the other proc-bind codegen test, it is ABI-number-sensitive. If `primary` is ever aliased or lowered differently, this file will fail directly.
- Study notes: minimal but targeted; it exists because `primary` was added later than the other proc-bind modes and needed separate regression coverage.
