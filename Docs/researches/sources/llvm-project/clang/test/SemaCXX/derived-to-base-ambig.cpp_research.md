# Research: sources/llvm-project/clang/test/SemaCXX/derived-to-base-ambig.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/derived-to-base-ambig.cpp`
Purpose: checks ambiguous derived-to-base conversions, especially with repeated and virtual inheritance, while ensuring overload resolution is not blocked too early. Symbols are `D`, `E2`, `F2`, and `overload_okay`. Integration role: guards conversion path analysis and ambiguity diagnostics; risk is confusing overload resolution with conversion viability checks.
