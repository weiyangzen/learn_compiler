# Research: sources/llvm-project/clang/test/CIR/Lowering/unary-expr-or-type-trait.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CIR/Lowering/unary-expr-or-type-trait.cpp`
Purpose: verifies constant folding of `sizeof` and `alignof` into lowered LLVM stores. Important symbols: `foo`, `foo2`, local unsigned-long temporaries. Dependencies/integration: tests semantic constant evaluation feeding CIR lowering. Risks/study notes: array cases are useful because they check total size vs base alignment behavior.
