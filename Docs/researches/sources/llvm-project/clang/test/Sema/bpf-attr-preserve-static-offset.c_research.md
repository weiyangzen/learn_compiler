# Research: sources/llvm-project/clang/test/Sema/bpf-attr-preserve-static-offset.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/bpf-attr-preserve-static-offset.c`
Purpose: AST-dump propagation test for `preserve_static_offset`. Struct `foo` and union `bar` are checked with `FileCheck` to ensure the attribute is present on records and propagated to inline/anonymous subrecords as intended. Integration role: this is about AST shape, not diagnostics.
