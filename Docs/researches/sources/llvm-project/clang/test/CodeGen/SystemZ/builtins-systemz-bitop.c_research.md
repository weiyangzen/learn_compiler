# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-bitop.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-bitop.c`
Purpose: Verifies new z17 bit-operation builtins lower to the right LLVM intrinsics. Important symbols are `test_bdepg`, `test_bextg`, and the expected `llvm.s390.bdepg` / `llvm.s390.bextg` calls, tested in both C and C++. Integration role is builtin declaration/semantic wiring for target CPU gated features. Risk/study note: argument legality and fallback behavior are not tested here.
