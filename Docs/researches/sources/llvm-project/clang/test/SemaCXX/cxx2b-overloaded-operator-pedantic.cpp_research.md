# Research: sources/llvm-project/clang/test/SemaCXX/cxx2b-overloaded-operator-pedantic.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2b-overloaded-operator-pedantic.cpp`
- Purpose: verifies that multi-parameter `operator[]` is treated as a compatibility warning, not a pedantic hard diagnostic, in C++23.
- Important symbols: `GH61582::operator[](int, int)`.
- Dependencies/configuration: one run in pedantic C++23, one run using `-Wpre-c++23-compat`; `expected-no-diagnostics` in pedantic mode and compat-warning only in compat mode.
- Integration role: protects warning-group routing for the C++23 overloaded subscript extension.
- Risks/study notes: small but important for warning classification regressions.
