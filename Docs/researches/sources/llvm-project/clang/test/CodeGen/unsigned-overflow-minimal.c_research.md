# Research: sources/llvm-project/clang/test/CodeGen/unsigned-overflow-minimal.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unsigned-overflow-minimal.c`
Purpose: checks minimal-runtime UBSan handler selection for unsigned add/sub/mul overflow. Globals `li/lj/lk` and `testlong*` functions are the full surface; risk is mapping to the non-minimal handler family.
