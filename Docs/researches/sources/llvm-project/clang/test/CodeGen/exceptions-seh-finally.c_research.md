# Research: sources/llvm-project/clang/test/CodeGen/exceptions-seh-finally.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/exceptions-seh-finally.c`
Purpose: extensive Windows SEH `__finally` lowering test covering normal/abnormal termination, labels, noreturn finally blocks, nested finally scopes, returns, and `__func__` capture. Important symbols are many user functions plus synthesized `?fin$...` helpers; risk is funclet shape, `llvm.localrecover` use, and duplicated emission of locals/labels inside finally bodies.
