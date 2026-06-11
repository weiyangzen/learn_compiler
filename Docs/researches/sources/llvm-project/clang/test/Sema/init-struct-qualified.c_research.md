# Research: sources/llvm-project/clang/test/Sema/init-struct-qualified.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/init-struct-qualified.c`
Purpose: ensures aggregate initialization into a `const` struct with nested aggregates and function-returned members is accepted. Important symbols/config: `NSPoint`, `NSSize`, `NSRect`, `NSZeroPoint`, `canvasSize()`, and `expected-no-diagnostics`; integration role is qualified aggregate init coverage; risk/study note: tiny acceptance test.
