# Research: sources/llvm-project/clang/test/CodeGen/variable-array.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/variable-array.c`
Purpose: regression test that VLA bounds in `sizeof` contexts still evaluate side effects. Functions `a`, `b`, and `c` call `puts` from array bound expressions; the critical study point is that type computation here is not side-effect-free.
