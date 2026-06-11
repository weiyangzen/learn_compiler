# Research: sources/llvm-project/clang/test/SemaCXX/enum-increment.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/enum-increment.cpp`
- Purpose: verifies that built-in increment/decrement is rejected for enums unless overloaded operators are supplied.
- Important configuration: plain `-verify`.
- Important symbols: unscoped enums `A` and `B`; custom `operator++` overloads for `B`.
- Dependencies/integration: covers unary operator semantic rules and overload resolution fallback from built-in rejection to user-defined operator acceptance.
- Risks/study notes: minimal but useful distinction between plain enum prohibition (`A`) and explicitly enabled behavior (`B`) via operators.
