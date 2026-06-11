# Research: sources/llvm-project/clang/test/CodeGen/bpf-abiinfo.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-abiinfo.c`
Purpose: checks BPF ABI lowering for small integer return types. `foo_bool`, `foo_char`, `foo_short`, and `foo_int` assert calls preserve `i1`, `i8`, `i16`, and `i32` return types rather than widening them unexpectedly, under both normal and experimental ABI lowering. Integration role: locks down scalar return ABI semantics for BPF. Risk/study note: important because BPF is register-based and silent widening can change verifier-visible IR.
