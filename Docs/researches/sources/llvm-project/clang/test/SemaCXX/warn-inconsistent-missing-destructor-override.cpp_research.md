# Research: sources/llvm-project/clang/test/SemaCXX/warn-inconsistent-missing-destructor-override.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-inconsistent-missing-destructor-override.cpp`
Purpose: tests `-Winconsistent-missing-destructor-override`, warning when a class already uses `override` style for methods but omits it on an overriding destructor. Symbols `C/D/E` encode the positive cases; integration is override detection plus warning-policy heuristics, and the main study note is the contrast with classes `A/B` where no virtual destructor chain exists.
