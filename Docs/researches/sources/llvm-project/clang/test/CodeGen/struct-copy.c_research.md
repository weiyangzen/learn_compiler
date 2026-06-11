# Research: sources/llvm-project/clang/test/CodeGen/struct-copy.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/struct-copy.c`
Purpose: checks both direct struct assignment and explicit `__builtin_memcpy` lower to `llvm.memcpy`. `foo` copies `*Q` into `*P`; `bar` calls `__builtin_memcpy(P, Q, sizeof(struct x))`. Risk is aggregate copy scalarization or missing pointer attribute propagation on the intrinsic declaration.
