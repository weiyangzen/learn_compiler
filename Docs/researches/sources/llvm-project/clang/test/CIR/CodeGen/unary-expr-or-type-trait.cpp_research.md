# Research: sources/llvm-project/clang/test/CIR/CodeGen/unary-expr-or-type-trait.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/unary-expr-or-type-trait.cpp`
Purpose: checks compile-time lowering of `sizeof` and `alignof` expressions for scalar, array, and vector/ext-vector types.

Important symbols/configuration: `foo()` covers `sizeof`; `foo2()` covers `alignof`; all checks are `cir.const #cir.int<...> : !u64i`. Cases include `bool`, `int`, `long`, `float`, `double`, fixed arrays, `vector_size(4)`, and `ext_vector_type(4)`.

Dependencies/integration: frontend constant evaluation feeds directly into CIR constants; no LLVM comparison here, only CIR text on stderr/stdout.

Risks/study notes: this file is a quick map of target-dependent layout assumptions for x86_64 Linux. The vector cases are especially useful because `vector_size` and `ext_vector_type` differ in both size and alignment expectations.
