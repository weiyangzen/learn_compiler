# Research: sources/llvm-project/clang/test/CodeGen/arm-homogenous.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-homogenous.c`
Purpose: broad HFA/HVA ABI classification test for structs, unions, arrays, vectors, variadics, and borderline register-fit cases on ARM and AArch64. Key symbols are the many aggregate typedefs plus calls/returns that prove whether values stay homogeneous, are coerced to integer arrays, or fall back to `sret`; the comments explicitly mark which unions should or should not count as homogeneous aggregates. This is high-value ABI study material because most risks are classification edge cases rather than simple type-size bugs.
