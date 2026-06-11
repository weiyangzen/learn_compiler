# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-section.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-section.c`
- Purpose: verifies section attributes on external globals, defined globals, and functions.
- Important symbols: `ext`, `glob`, `func_in_section`, sections `.shared` and `.custom_fn`.
- Dependencies/integration: checks CIR `section = "..."` attrs and LLVM section emission.
- Risks/study notes: no COMDAT/linkage interaction is covered; this is pure attribute propagation.
