# Research: sources/llvm-project/clang/test/SemaCXX/decltype-crash.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/decltype-crash.cpp`
- Purpose: regression test ensuring `decltype` misuse in C++98 yields diagnostics instead of crashing.
- Important symbols: `decltype(a()) c;` inside C++98 mode.
- Dependencies/configuration: C++98 with `-Wc++11-compat`.
- Integration role: parser error recovery and keyword-compat warning coverage.
- Risks/study notes: purely defensive crash/regression test.
