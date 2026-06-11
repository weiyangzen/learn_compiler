# Research: sources/llvm-project/clang/test/CodeGen/X86/prefetchi-error.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/prefetchi-error.c`
Purpose: negative test for builtin argument-range checking on `__builtin_ia32_prefetchi`. Important symbol is the invalid locality argument `1`, expected to be outside valid range `[2, 3]`. Integration role: frontend diagnostic coverage for immediate constraints. Risk/study note: this complements the positive prefetchi lowering test by fixing the accepted enum space.
