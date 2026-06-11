# Research: sources/llvm-project/clang/test/CodeGen/windows-seh-abnormal-exits.c

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-seh-abnormal-exits.c`
Regression for `AbnormalTermination()` semantics in a `__finally` that is exited via `continue`, `goto`, `__leave`, and `return`. The function `seh_abnormal_exits` is the whole test; integration role is correct propagation of cleanup destination state into the finally helper.
