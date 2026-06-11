# Research: sources/llvm-project/clang/test/CodeGen/ubsan-trap-merge.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-trap-merge.c`
Purpose: exhaustive regression test for UBSan overflow lowering under trap mode, full handlers, minimal runtime, and sanitize-merge toggles. Symbols `f`, `g`, `h`, and `m` generate distinct and repeated overflow sites; the core risks are block merging, `nomerge` attribute attachment, and consistent branch-weight metadata.
