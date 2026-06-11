# Research: sources/llvm-project/clang/test/CodeGen/ubsan-ignorelist.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-ignorelist.c`
Purpose: plain-file counterpart to the VFS ignorelist test. `hash` should be suppressible by function or source ignorelists while `add` remains instrumented unless the whole file is ignored; risk is ignorelist matching at the wrong granularity.
