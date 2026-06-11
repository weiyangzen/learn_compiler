# Research: sources/llvm-project/clang/test/InterfaceStubs/inline.h

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/inline.h`
Purpose: helper header contributing an inline function with a static local to `inline.c`. Important symbols: `bar` and its static local `var`. Integration: tests whether included inline definitions participate in stub generation. Risk/study: header-only, but symbol ownership/export semantics are the point.
