# Research: sources/llvm-project/clang/test/DebugInfo/CXX/method-nodebug.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/method-nodebug.cpp`
Confirms a method marked `__attribute__((nodebug))` (`absent`) is omitted from emitted debug info while an ordinary method declaration (`present`) remains. This is a focused filtering test on class method metadata, with low surface area but important behavior for selective debug suppression.
