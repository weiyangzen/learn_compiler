# Research: sources/llvm-project/clang/test/Modules/Inputs/PR21687/b.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR21687/b.h`
Includes `a.h` and defines `X *n = new X;`; forces dynamic allocation at namespace scope. Role is codegen/serialization regression. Risk/study: global side effect is intentional.
