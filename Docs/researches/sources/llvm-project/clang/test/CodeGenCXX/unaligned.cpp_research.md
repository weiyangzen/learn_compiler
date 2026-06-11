# Research: sources/llvm-project/clang/test/CodeGenCXX/unaligned.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/unaligned.cpp`
Purpose: confirm `alignof(__unaligned int)` lowers to `1` under MS extensions. The whole test is `foo()` returning that constant, so it acts as a minimal semantic baseline for `__unaligned`. Risk is front-end type system drift rather than IR complexity.
