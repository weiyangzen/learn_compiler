# Research: sources/llvm-project/clang/test/Sema/builtin-assume-separate-storage.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-assume-separate-storage.c`
Purpose: validates `__builtin_assume_separate_storage` pointer-only arguments and notes unconditional evaluation of arguments. `nonconst()` is used to ensure no false side-effect warnings, while integer arguments error. Integration role: semantic contract test for aliasing assumptions.
