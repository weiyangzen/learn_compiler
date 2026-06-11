# Research: sources/llvm-project/clang/test/CodeGen/bpf-stack-protector.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-stack-protector.c`
Purpose: ensures stack protector options are ignored, with warnings, for BPF targets and do not add `ssp` attributes. `test1` contains a variable-length array to look like a stack-protector candidate, while RUN lines cover `-fstack-protector`, `-all`, and `-strong`. Integration role: locks down unsupported-feature diagnostics and attribute absence for BPF. Risk/study note: the function body is intentionally “stack-protector-worthy” to make the absence meaningful.
