# Research: sources/llvm-project/clang/test/Analysis/NewDeleteLeaks-PR18394.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDeleteLeaks-PR18394.cpp`
Small regression ensuring destructor loops do not cause spurious leaks. `A::~A()` loops calling `f()`, `error()` allocates then deletes `A`, and the file expects no diagnostics under aggressive graph trimming/loop limits. Study note: the bug was performance/state handling, not ownership semantics.
