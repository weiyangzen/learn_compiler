# Research: sources/llvm-project/clang/test/Sema/builtin-alloca-with-align.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-alloca-with-align.c`
Purpose: validates `__builtin_alloca_with_align` argument typing and alignment constraints. Cases cover negative/non-power-of-two/non-constant/too-small alignment, wrong first-arg type, extra arguments, and a warning when `__alignof__` bytes are mistakenly supplied instead of bits. Integration role: front-end enforcement for a stack-allocation builtin with target-sensitive minimum alignment.
