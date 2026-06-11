# Research: sources/llvm-project/clang/test/Index/fixit-sysheader-test.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/fixit-sysheader-test.cpp`
Purpose: compares overload diagnostics/fix-it emission for calls into a system header versus a user header. Study note: both calls get the same viability message, but only the user-header case produces two fix-its, which is the behavior boundary under test.
