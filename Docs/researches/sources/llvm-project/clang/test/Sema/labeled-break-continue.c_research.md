# Research: sources/llvm-project/clang/test/Sema/labeled-break-continue.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/labeled-break-continue.c`
Purpose: validates named-loop `break`/`continue` semantics for C2y and Clang’s `-fnamed-loops` extension, including invalid targets through nesting, statement expressions, blocks, and switches. Important symbols/config: many labeled loops/switches `l1`..`l4`, `a`..`e`, `true`, Blocks support, and dual runs for C23 extension mode and C++; integration role is control-flow name-resolution coverage; risk/study note: diagnostics distinguish “not an enclosing loop”, “not an enclosing loop or switch”, and “continue refers to switch”.
