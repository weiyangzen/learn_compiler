# Research: sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-4.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-preserve-access-index-4.c`
Purpose: negative/partial propagation case where outer `s3` and inner `s1` lack the attribute but `s2` has it. FileCheck requires no preserve intrinsic for the unattributed struct layers while still preserving the union/array path within `s2`. Integration role: documents that preserve-access-index is not inferred transitively across unattributed records. Risk/study note: this boundary behavior is easy to get wrong in recursive codegen.
