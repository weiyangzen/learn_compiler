# Research: sources/llvm-project/clang/test/DebugInfo/BPF/bpf-attr-type-tag-atomic.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/BPF/bpf-attr-type-tag-atomic.c`
Purpose: validates interaction between BTF type tags and `_Atomic`/`volatile` wrappers in debug info. Key globals are `g1` and `g2`; integration is correct layering of `pointer -> volatile -> atomic -> basic` plus annotations. This is ABI-adjacent because the type-wrapper order is semantically meaningful for BPF consumers.
