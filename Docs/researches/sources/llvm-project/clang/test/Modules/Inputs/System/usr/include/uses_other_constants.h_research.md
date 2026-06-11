# Research: sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/uses_other_constants.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/System/usr/include/uses_other_constants.h`
`@import other_constants; #include <float.h>`; tests a system header depending on another imported constants module. Risk/study: mixed import/include layering.
