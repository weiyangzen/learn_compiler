# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-debug.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-debug.cpp`
Purpose: broader debug-mode regression suite for why safe-buffer fix-its are refused. Important cases: unsupported gadgets (`ULCArraySubscript`, `PtrToPtrAssignment`), multiple declarators, default arguments, global variables, decomposition bindings, unclaimed uses, and 2D-array element decay. Integration role is to keep developer-facing debug notes stable while verifying ordinary warnings still appear and no parseable fix-its leak in unsupported cases. Study note: the file explicitly assumes these examples remain unsupported; if support improves, the test must be rewritten.
