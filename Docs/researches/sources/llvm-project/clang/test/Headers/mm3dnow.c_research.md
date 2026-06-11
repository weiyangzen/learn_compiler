# Research: sources/llvm-project/clang/test/Headers/mm3dnow.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/mm3dnow.c`
- Purpose: Deprecation and availability test for `<mm3dnow.h>`.
- Notes: On x86 targets the header should parse and emit deprecation warnings unless `_CLANG_DISABLE_CRT_DEPRECATION_WARNINGS` is defined; on non-x86 it should stay inert. `_m_prefetch` and `_m_prefetchw` force real declaration use.
