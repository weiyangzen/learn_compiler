# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/s390x-packed-struct-func-arg.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/s390x-packed-struct-func-arg.c`
- Purpose: ABI/codegen test for passing a packed subobject of a non-packed struct type as a function argument.
- Important symbols: `struct S0`, packed `struct S1`, `f(struct S0)`, `g(void)`.
- Configuration: `-target-cpu z13`, emit LLVM IR.
- Dependencies: struct layout, bit-field handling, and memcpy-based argument materialization.
- Integration role: checks that loading `g.S0_member` from a packed container copies into an aligned temporary before passing as `struct S0`.
- Risks: exact `alloca` alignment and `memcpy` emission are ABI-sensitive and optimizer-sensitive.
- Study notes: a compact example of how packed storage and formal parameter ABI type can diverge.
