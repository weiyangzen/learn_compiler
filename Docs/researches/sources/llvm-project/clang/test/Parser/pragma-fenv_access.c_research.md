# Research: sources/llvm-project/clang/test/Parser/pragma-fenv_access.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/pragma-fenv_access.c`
- Purpose: tests standard `#pragma STDC FENV_ACCESS` parsing plus constant-expression consequences under strict FP modes.
- Key details: invalid pragma argument warning, placement error inside a non-leading statement, and then file-scope `ON` mode affecting whether floating computations can appear in integer constant expressions. C and C++ modes are both covered, with optional experimental interpreter runs.
- Integration/risk/study notes: mixes pragma parsing with constant-evaluation policy; valuable for understanding how parser-set FP state feeds later semantic checks.
