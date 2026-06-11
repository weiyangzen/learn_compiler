# Research: sources/llvm-project/clang/test/CodeGen/bpf-union-argument.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-union-argument.c`
Purpose: union analogue of the previous file. `foo1` and `foo2` verify coercion of `union t2` to `i64`, `union t3` to `[2 x i64]`, and large `union t4` byval, with matching call sites in `foo3`. Integration role: covers union-size/classification rules in BPF ABI lowering. Risk/study note: anonymous-struct members inside unions do not change the ABI expectation.
