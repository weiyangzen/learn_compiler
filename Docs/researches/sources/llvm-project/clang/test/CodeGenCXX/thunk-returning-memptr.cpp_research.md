# Research: sources/llvm-project/clang/test/CodeGenCXX/thunk-returning-memptr.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/thunk-returning-memptr.cpp`
Regression for a thunk returning a member pointer aggregate on i686. The thunk must forward through the caller-provided sret slot with a tail call, not copy through a local temporary. ABI risk is incorrect return-object placement.
