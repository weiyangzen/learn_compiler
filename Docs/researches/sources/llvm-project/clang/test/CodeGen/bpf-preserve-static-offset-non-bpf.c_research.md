# Research: sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-non-bpf.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-non-bpf.c`
Purpose: negative test proving `preserve_static_offset` is ignored on non-BPF targets. `bar` accesses `p->a`, and FileCheck ensures no preserve intrinsic is emitted on x86_64. Integration role: documents target gating for the attribute. Risk/study note: important to avoid leaking BPF-only intrinsics into generic IR.
