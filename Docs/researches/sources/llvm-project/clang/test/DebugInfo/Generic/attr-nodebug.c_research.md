# Research: sources/llvm-project/clang/test/DebugInfo/Generic/attr-nodebug.c

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/attr-nodebug.c`
Tests C `nodebug` at function scope: `t1` should contain no `llvm.dbg.*`, no `!dbg`, and no `DISubprogram`, while ordinary `t2` should. It is the straight C analogue of the C++ `nodebug` behavior tests.
