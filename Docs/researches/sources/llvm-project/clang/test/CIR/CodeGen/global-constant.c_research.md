# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-constant.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-constant.c`
- Purpose: ensures simple `const` globals are emitted as true constants and remain addressable when used.
- Important symbols: `global_no_use`, `global_used`, `get_float_ptr`.
- Dependencies/integration: compares `cir.global constant` with LLVM `constant` globals.
- Risks/study notes: minimal coverage; it does not test linkage differences or section placement for constants.
