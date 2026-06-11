# Research: sources/llvm-project/clang/test/CodeGen/ubsan-pass-object-size.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-pass-object-size.c`
Purpose: tests how `pass_object_size` influences UBSan array-bounds instrumentation. Symbols `foo`, `bar`, `baz`, `mat`, `pat`, `cat`, and `bat` distinguish object-size kinds, zero-sized types, shadowing that loses metadata, and normal array parameters; the fragile part is metadata propagation through local aliases.
