# Research: sources/llvm-project/clang/test/DebugInfo/Generic/attr-nodebug2.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-nodebug2.c`
Regression test for a prior crash involving optimized `nodebug` functions; `use()` should retain normal debug info while `t1()` has none and no invalid metadata attachments. This specifically guards consistency of definition metadata under optimization.
