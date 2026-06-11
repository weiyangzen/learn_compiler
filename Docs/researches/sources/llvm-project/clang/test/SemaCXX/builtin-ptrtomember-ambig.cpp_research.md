# Research: sources/llvm-project/clang/test/SemaCXX/builtin-ptrtomember-ambig.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-ptrtomember-ambig.cpp`
Purpose: tests ambiguity in built-in `operator->*` when both `A*` and `const A*` conversions are viable. Important symbols: `R`, `B`, `C`, `foo`. Dependencies/config: C++11 verify test. Integration role: locks overload-resolution notes for built-in pointer-to-member candidates. Risks/study notes: exact candidate-note text matters.
