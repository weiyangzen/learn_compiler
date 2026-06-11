# Research: sources/llvm-project/clang/test/DebugInfo/CXX/enum-metadata-collision.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/enum-metadata-collision.cpp`
Purpose: crash regression for temporary metadata collisions when template records and their enum users are instantiated in separate local scopes. Key symbols are `Struct1<T>::enumValue1`, local `Struct3`, and functions `function2/3`. Integration is DI node uniquing/resolution.
