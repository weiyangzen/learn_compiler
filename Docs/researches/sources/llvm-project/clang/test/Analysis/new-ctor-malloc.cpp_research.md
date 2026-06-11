# Research: sources/llvm-project/clang/test/Analysis/new-ctor-malloc.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/new-ctor-malloc.cpp`
Purpose: cross-check between `operator new` implemented via `malloc` and leak/nullability diagnostics. Important symbols are a throwing `operator new` that may return `nullptr`, expected notes on allocation, and a leaked `new int`; integration role is the boundary between `unix.Malloc` allocation tracking and C++ new semantics. Risk/study note: the operator is intentionally ill-formed/buggy, so the file asserts both the null-return diagnostic and the later leak path.
