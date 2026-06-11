# Research: sources/llvm-project/clang/test/CodeGen/bpf-preserve-access-index.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-access-index.c`
Purpose: positive counterpart to the previous file using `#define _(x) (__builtin_preserve_access_index(x))`. `test` must emit struct/array/union preserve intrinsics and no residual builtin call text. Integration role: validates explicit builtin lowering for CO-RE relocation anchors. Risk/study note: this is the canonical direct-builtin case.
