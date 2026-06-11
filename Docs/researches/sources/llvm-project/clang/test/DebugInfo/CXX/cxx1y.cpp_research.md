# Research: sources/llvm-project/clang/test/DebugInfo/CXX/cxx1y.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/cxx1y.cpp`
Purpose: checks debug info for `auto` return functions, imported entities from `using`, and static member functions defined out of class. Key symbols are `foo::func`, `ns::f2/f3`, and the compile unit’s `imports:` list. Study note: the FIXME notes a scope mismatch for the static member definition.
