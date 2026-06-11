# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ctor.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ctor.cpp`
Purpose: very small constructor debug-info smoke test. Key symbols are `X::X(int)` and member assignment `value = v;`; integration is that constructor code carries debug locations. The active check is minimal because earlier detailed checks were disabled.
