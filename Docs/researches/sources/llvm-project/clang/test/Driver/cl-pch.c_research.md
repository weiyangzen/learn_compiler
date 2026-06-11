# Research: sources/llvm-project/clang/test/Driver/cl-pch.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-pch.c`
- Purpose: PCH language-mode coverage for `.c` inputs in clang-cl.
- Key coverage: `/Yc` on C emits `c-header`; `/TP` or `/Tp` make it `c++-header`; later `/TC` restores C.
- Dependencies/integration: `%clang_cl -v` and `FileCheck`.
- Risks/study notes: a focused complement to `cl-pch.cpp`, mainly about language inference.
