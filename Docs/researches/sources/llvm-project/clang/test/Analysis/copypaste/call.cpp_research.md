# Research: sources/llvm-project/clang/test/Analysis/copypaste/call.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/call.cpp`
Negative tests around call expressions in clone signatures. The checker must distinguish different callees, different function-template arguments, padding-sensitive template-argument order, and it must not crash on function pointers or member calls on template instantiations.
