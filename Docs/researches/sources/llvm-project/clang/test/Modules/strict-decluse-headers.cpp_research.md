# Research: sources/llvm-project/clang/test/Modules/strict-decluse-headers.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/strict-decluse-headers.cpp`
Purpose: strict-decluse regression at header-build time rather than normal TU import time. Important setup is synthetic headers `foo.h`, `bar.h`, `baz.h` with module `X`, and expected error that `bar.h`’s include of `foo.h` is not covered by a dependency. Integration role is ensuring strict-decluse applies during module/header compilation too.
