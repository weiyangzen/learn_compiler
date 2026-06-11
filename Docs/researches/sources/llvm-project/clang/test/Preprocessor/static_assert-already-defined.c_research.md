# Research: sources/llvm-project/clang/test/Preprocessor/static_assert-already-defined.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/static_assert-already-defined.c`
Purpose: ensures Clang does not auto-inject a `static_assert` macro in MS-compatibility C mode when one already exists. It tests both definition orders around a separately defined `assert` macro, with and without `-fms-compatibility`. Integration role is compatibility hygiene for Clang’s Microsoft emulation. Risk is silent macro redefinition if this behavior regresses.
