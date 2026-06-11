# Research: sources/llvm-project/clang/test/CodeGen/ubsan-ignorelist-vfs.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-ignorelist-vfs.c`
Purpose: checks UBSan ignorelist loading through a VFS overlay, including missing mapped files. Symbols `hash` and `add` validate per-function suppression while RUN lines stress virtual path resolution; risk is incorrect overlay lookup or wrong ENOENT reporting.
