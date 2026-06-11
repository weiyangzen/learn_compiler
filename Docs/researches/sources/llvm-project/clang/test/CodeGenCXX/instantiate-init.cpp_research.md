# Research: sources/llvm-project/clang/test/CodeGenCXX/instantiate-init.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/instantiate-init.cpp`
- Purpose: regression for parenthesized/braced initializer-list construction during template instantiation.
- Important symbols/config: local `std::initializer_list`, `ParenBraceInitList::Vector`, `Base(Vector)`, template `f<int>()` performing `Base({0});`.
- Dependencies/integration: x86_64 Linux, both C++14 and C++17.
- Risks/study notes: ensures temporary `Vector` is constructed and destroyed even when used as a base-constructor argument via braced init.
