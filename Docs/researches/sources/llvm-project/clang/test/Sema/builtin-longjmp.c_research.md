# Research: sources/llvm-project/clang/test/Sema/builtin-longjmp.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-longjmp.c`
Purpose: verifies where `__builtin_longjmp` / `__builtin_setjmp` lower to LLVM SJLJ intrinsics and where they are rejected. `do_jump` and `do_setjmp` are compiled under multiple targets, with `FileCheck` expecting intrinsic calls on supported ones and `expected-error` on unsupported ones. Integration role: bridges Sema target support with IR lowering contracts.
