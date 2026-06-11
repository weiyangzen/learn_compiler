# Research: sources/llvm-project/clang/test/Layout/dump-complete-invalid.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/dump-complete-invalid.cpp`
Purpose: verifies complete-layout dumping does not crash on invalid/incomplete base-class declarations. Important symbols: forward `Incomplete` and invalid `struct Invalid : Incomplete`. Integration: negative robustness test for layout dumper. Risk/study: success criterion is safe diagnostics, not emitted layout.
