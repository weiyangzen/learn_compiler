# Research: sources/llvm-project/clang/test/Modules/asm-goto.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/asm-goto.c`
Purpose: checks LLVM IR/codegen for a module-imported function using `asm goto`/`callbr`. Dependency: `a.h` from `Inputs/asm-goto`. Role: ensures module deserialization preserves the special control-flow builtin form. Risk: IR shape is the target, not semantics.
