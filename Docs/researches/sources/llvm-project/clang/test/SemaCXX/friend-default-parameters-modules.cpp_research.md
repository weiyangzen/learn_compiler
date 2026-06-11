# Research: sources/llvm-project/clang/test/SemaCXX/friend-default-parameters-modules.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/friend-default-parameters-modules.cpp`
Purpose: verifies that a friend declaration of a function template inside a class does not interfere with the default argument on the primary declaration when compiled through Clang modules. Symbols/config: split-file setup with `modules.map`, `foo.h`, and `main.cc`; function template `Create`, class template `ObjImpl`, and friend `void ::Create(const void*)`. Dependencies/integration: exercises module serialization/deserialization plus friend/default-argument semantics in C++20. Risks/study: the module path matters here; this is guarding against loss or duplication of default-argument state across PCM boundaries.
