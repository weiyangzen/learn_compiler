# Research: sources/llvm-project/clang/test/Sema/attr-micromips.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-micromips.c`
Purpose: MIPS-specific validation for `micromips`/`nomicromips` and conflicts with `mips16`. Important cases are wrong arity, wrong-subject errors, accepted standalone declarations, and conflict diagnostics across both attribute orders and mixed declaration styles. Integration role: guards mutually exclusive code-generation mode switches on MIPS. Study note: unlike some attributes, wrong-subject misuse is an error here, not a warning.
