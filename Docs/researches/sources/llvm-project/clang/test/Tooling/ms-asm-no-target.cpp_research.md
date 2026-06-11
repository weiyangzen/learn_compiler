# Research: sources/llvm-project/clang/test/Tooling/ms-asm-no-target.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/ms-asm-no-target.cpp`
Purpose: regression that `clang-check` initializes the right target so MS-style inline asm is accepted when targeting x86_64 Apple Darwin. The source only defines `Break()` with `__asm { int 3 }`. Study note: this is target-initialization plumbing, not codegen.
