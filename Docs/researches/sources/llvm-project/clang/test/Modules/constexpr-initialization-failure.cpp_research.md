# Research: sources/llvm-project/clang/test/Modules/constexpr-initialization-failure.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/constexpr-initialization-failure.cpp`
Purpose: regression for importing a header unit that defines a constexpr object of a union-containing type, then declaring another constexpr object in the main TU. Role: ensures module import does not break constexpr initialization / layout assumptions. Risks: split-file harness and header-unit flow are essential.
