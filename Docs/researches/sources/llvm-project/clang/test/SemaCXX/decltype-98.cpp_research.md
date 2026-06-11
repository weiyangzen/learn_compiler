# Research: sources/llvm-project/clang/test/SemaCXX/decltype-98.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/decltype-98.cpp`
- Purpose: confirms GNU-style `__decltype` remains usable in C++98 mode.
- Important symbols: `extern int x; __decltype(1) x = 3;`.
- Dependencies/configuration: C++98, `expected-no-diagnostics`.
- Integration role: compatibility regression for Clang’s GNU extension spelling independent of standard `decltype`.
- Risks/study notes: tiny extension-preservation test.
