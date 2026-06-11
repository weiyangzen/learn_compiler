# Research: sources/llvm-project/clang/test/Sema/incorrect_pure.cpp

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/incorrect_pure.cpp`
Purpose: warns on inappropriate GNU `pure`/`const` attributes on constructors, destructors, `void` functions, and redundant `pure` when `const` is present. Important symbols/config: `[[gnu::pure]]`, `[[gnu::const]]`, and method `A::m`; integration role is attribute applicability checking in C++; risk/study note: constructors/destructors conceptually return `void`, so they fall under the same rule.
