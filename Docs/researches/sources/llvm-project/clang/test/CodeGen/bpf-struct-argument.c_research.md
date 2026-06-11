# Research: sources/llvm-project/clang/test/CodeGen/bpf-struct-argument.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-struct-argument.c`
Purpose: tests BPF ABI lowering for struct arguments of different sizes, including empty structs, coercion into integer arrays, and byval passing. `foo1`, `foo2`, and calls in `foo3` check that `t2` becomes `i32`, `t3` becomes `[2 x i64]`, and large `t4` is passed byval. Integration role: defines frontend IR signature shaping for aggregate parameters on BPF. Risk/study note: both normal and experimental ABI lowering must agree.
