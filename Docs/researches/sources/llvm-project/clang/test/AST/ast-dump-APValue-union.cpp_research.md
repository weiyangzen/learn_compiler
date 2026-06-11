# Research: sources/llvm-project/clang/test/AST/ast-dump-APValue-union.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-union.cpp`
Purpose: validates constexpr union APValue printing for direct active members and nested inner unions with default initializers. `U0`..`U3` cover scalar members, inner named unions, array members, and designated initialization of outer vs inner active fields; `Test()` checks active-member selection. Risk is high sensitivity to how active union member names are qualified in the dump.
