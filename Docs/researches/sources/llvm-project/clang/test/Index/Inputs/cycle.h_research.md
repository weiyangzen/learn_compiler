# Research: sources/llvm-project/clang/test/Index/Inputs/cycle.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/Inputs/cycle.h`
Self-including header (`#include "cycle.h"`), used to exercise include-cycle handling. Risk is deliberate recursion, mitigated by the driver/test harness rather than the file itself.
