# Research: sources/llvm-project/clang/test/Sema/bpf-attr-preserve-static-offset-warns-nonbpf.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/bpf-attr-preserve-static-offset-warns-nonbpf.c`
Purpose: non-BPF warning behavior for `preserve_static_offset`. Macros attach it to a struct and union, both yielding unknown-attribute warnings. Integration role: distinguishes target-specific attribute registration from generic parsing.
