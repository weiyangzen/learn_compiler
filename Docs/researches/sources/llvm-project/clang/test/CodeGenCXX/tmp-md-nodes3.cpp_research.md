# Research: sources/llvm-project/clang/test/CodeGenCXX/tmp-md-nodes3.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/tmp-md-nodes3.cpp`
Checks that creating a varargs thunk by cloning a function with unresolved local DI types does not crash and still produces verifiable DWARF. The local incomplete enum/class declarations inside `CBdVfsImpl::ReqCacheHint` are the point of the regression.
