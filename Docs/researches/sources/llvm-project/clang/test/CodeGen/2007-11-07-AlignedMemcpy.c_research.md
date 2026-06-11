# Research: sources/llvm-project/clang/test/CodeGen/2007-11-07-AlignedMemcpy.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-11-07-AlignedMemcpy.c`
Purpose: compile-only smoke around zero-initialized local array `int Qux[33] = {0};`. Likely guards aligned memset/memcpy generation though no explicit check is present.
