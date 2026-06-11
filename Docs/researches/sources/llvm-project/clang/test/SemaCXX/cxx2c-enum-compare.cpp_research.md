# Research: sources/llvm-project/clang/test/SemaCXX/cxx2c-enum-compare.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2c-enum-compare.cpp`
- Purpose: tests new hard errors for invalid enum/floating comparison, mixed-enum arithmetic, and mixed-enum conditional expressions.
- Important symbols: enums `E1`, `E2`; operations `e <= 3.7`, `f - e`, `1 ? e : f`.
- Dependencies/configuration: C++2c, with and without `-Wno-enum-enum-conversion`.
- Integration role: confirms these are semantic errors, not just warnings suppressed by existing warning flags.
- Risks/study notes: very targeted file; useful mainly for warning/error boundary changes.
