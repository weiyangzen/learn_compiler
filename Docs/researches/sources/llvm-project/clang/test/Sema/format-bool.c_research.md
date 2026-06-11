# Research: sources/llvm-project/clang/test/Sema/format-bool.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-bool.c`
Format-check test for boolean arguments in C/C++/ObjC, with optional `-Wformat-type-confusion`. `p`, global `b`, and Objective-C `NSString` methods show that `%c`/`%lc` on booleans warn specially, while integer formats mostly follow promotion rules and floating/long formats warn normally. Integration role is type-aware format diagnostics for `_Bool`/`bool`.
