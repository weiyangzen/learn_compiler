# Research: sources/llvm-project/clang/test/Tooling/clang-check-strip-o.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-strip-o.cpp`
Purpose: verifies `clang-check` strips `-o foo`/`-ofoo` and similar job options from a compile command before invoking Clang. The `-extra-arg=-v` output is checked to ensure those flags are absent. Integration role is driver-argument sanitation.
