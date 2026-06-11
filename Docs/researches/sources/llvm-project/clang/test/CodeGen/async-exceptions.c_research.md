# Research: sources/llvm-project/clang/test/CodeGen/async-exceptions.c

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/async-exceptions.c`
Purpose: checks Windows SEH IR generation under `-fasync-exceptions -fms-compatibility`, including `__try/__except` lowering. Important symbol is `a`, with expected `__C_specific_handler`, `llvm.seh.try.begin/end`, `catchswitch`, `catchpad`, and `llvm.eh.exceptioncode`. Integration role is MSVC-compatible exception IRGen; risks are malformed funclets/personality use or broken control flow around async exceptions.
