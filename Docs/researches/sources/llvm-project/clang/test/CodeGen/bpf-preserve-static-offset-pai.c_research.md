# Research: sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-pai.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-pai.c`
Purpose: verifies `preserve_static_offset` and `preserve_access_index` can coexist on the same BPF record without interfering during IR generation. `bar` on `struct foo __ctx __pai` should emit the static-offset intrinsic and then a normal GEP/load. Integration role: protects composability of two BPF-specific address-preservation mechanisms. Risk/study note: this file only checks IR generation stage, not later CO-RE rewriting.
