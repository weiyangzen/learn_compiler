# Research: sources/llvm-project/clang/test/Sema/warn-cast-function-type-win.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-cast-function-type-win.c`
- Purpose: platform-conditional test for function-pointer casts from `GetProcAddress`-style APIs.
- Important symbols: `FARPROC1`, `FARPROC2`, `GetProcAddress1/2`, `test1_type`, `test2_type`.
- Dependencies/integration: Windows triples suppress warnings for common `GetProcAddress` idioms; Linux and strict C++ modes diagnose incompatible casts.
- Risks/study notes: this file is mostly about target-specific compatibility policy rather than generic type theory.
