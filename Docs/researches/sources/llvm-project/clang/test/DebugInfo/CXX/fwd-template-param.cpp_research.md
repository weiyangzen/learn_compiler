# Research: sources/llvm-project/clang/test/DebugInfo/CXX/fwd-template-param.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/fwd-template-param.cpp`
Purpose: checks optional emission of template parameter children on forward-declared template instantiations under `-debug-forward-template-params`. Key symbol is `A<int> *p;`. Study note: this is purely about whether forward-decl DI carries template-arg detail.
