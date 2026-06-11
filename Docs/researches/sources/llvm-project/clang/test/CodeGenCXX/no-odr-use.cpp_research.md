# Research: sources/llvm-project/clang/test/CodeGenCXX/no-odr-use.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no-odr-use.cpp`
Purpose: verifies certain constexpr/static-member uses avoid odr-use and can be folded to private constants, while C++20 changes emission for constexpr static data members. Key symbols are `A a` inside `f(int)` and `PR42276::State::m`. Dependencies/integration: constant evaluation plus standard-version-dependent emission. Risks/study notes: compare C++11 private `.const` materialization versus C++20 linkonce-odr definition.
