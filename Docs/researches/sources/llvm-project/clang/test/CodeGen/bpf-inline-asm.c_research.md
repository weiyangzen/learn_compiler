# Research: sources/llvm-project/clang/test/CodeGen/bpf-inline-asm.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-inline-asm.c`
Purpose: validates inline-asm constraint lowering on BPF, including generic `r` and 32-bit `w` constraints under ALU32/v3 support. `test_generic_constraints` checks 32-bit and 64-bit values pick the right IR operand widths, while `test_constraint_w` checks `=w,w` is preserved. Integration role: ensures frontend constraint parsing matches BPF register classes and width semantics. Risk/study note: the same `"r"` constraint is width-sensitive based on operand type.
