# Research: sources/llvm-project/clang/test/Parser/ms-empty-enum.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/ms-empty-enum.c`
- Purpose: Microsoft extension diagnostics for empty enums and fixed underlying enum types in C.
- Key details: `A`, `B`, and `C` cover empty enum bodies and `enum : unsigned {}`.
- Integration/risk/study notes: feature-warning gating under `-fms-extensions`.
