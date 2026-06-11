# Research: sources/llvm-project/clang/test/CodeGen/imaginary.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/imaginary.c`
Purpose: verifies Clang diagnoses unsupported `_Imaginary` types without crashing during IR generation. The only symbol is `double _Imaginary foo`. Dependencies are semantic diagnostics for unsupported language extensions. Integration role is error-path stability.
