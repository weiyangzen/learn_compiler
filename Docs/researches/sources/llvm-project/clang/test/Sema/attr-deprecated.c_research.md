# Research: sources/llvm-project/clang/test/Sema/attr-deprecated.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-deprecated.c`
Purpose: broad GNU `deprecated` test without and with message-support feature detection. Important symbols cover functions, variables, struct fields, typedefs, enums/enumerators, `sizeof`, casts, arrays, local declarations, deprecated declarations that should suppress duplicate warnings, and typedef redefinition under different C standards. Integration role: this is the main legacy deprecation regression suite for C mode. Risks/study notes: note counts vary by C standard because typedef redefinition rules differ.
