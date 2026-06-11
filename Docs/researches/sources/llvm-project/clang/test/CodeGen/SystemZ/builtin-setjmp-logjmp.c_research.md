# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtin-setjmp-logjmp.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtin-setjmp-logjmp.c`
Purpose: Simple builtin expansion test for `__builtin_setjmp` and `__builtin_longjmp` on SystemZ. Important symbols are `buf`, `foo`, and `foo1`; checks require `llvm.eh.sjlj.setjmp` and `llvm.eh.sjlj.longjmp` intrinsics plus `unreachable` after longjmp. Integration role is exception/runtime support lowering. Risk/study note: only builtin expansion is covered, not interaction with real control flow.
