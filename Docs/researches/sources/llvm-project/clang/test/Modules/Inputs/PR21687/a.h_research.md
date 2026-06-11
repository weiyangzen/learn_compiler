# Research: sources/llvm-project/clang/test/Modules/Inputs/PR21687/a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR21687/a.h`
Declares polymorphic `struct X { X(); virtual ~X(); };`; baseline for ctor/dtor/new tests. Risk/study: complete type with virtual dtor triggers codegen paths.
