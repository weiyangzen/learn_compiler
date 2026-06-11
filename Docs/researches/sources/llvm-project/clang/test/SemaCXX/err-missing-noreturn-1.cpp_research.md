# Research: sources/llvm-project/clang/test/SemaCXX/err-missing-noreturn-1.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/err-missing-noreturn-1.cpp`
- Purpose: confirms Clang emits the normal missing-return error even when `-Wmissing-noreturn` is enabled.
- Important configuration: `-Wmissing-noreturn -Wreturn-type -Werror=return-type`.
- Important symbols: destructor-bearing `rdar8875247`, function `rdar8875247_test()`.
- Dependencies/integration: checks diagnostic prioritization/interplay between noreturn analysis and guaranteed missing return in a non-void function.
- Risks/study notes: tiny regression guard; destructor presence can affect CFG-based return-path analysis.
