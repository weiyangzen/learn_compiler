# Research: sources/llvm-project/clang/test/Analysis/ftime-trace-removeDead.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/ftime-trace-removeDead.cpp`
- Purpose: checks that `ExprEngine::removeDead` appears in time-trace output.
- Important symbols: simple `coin` loop and `x / y` division-by-zero bug.
- Integration/risk notes: the diagnostic is incidental; the real contract is presence of a remove-dead timing scope.
