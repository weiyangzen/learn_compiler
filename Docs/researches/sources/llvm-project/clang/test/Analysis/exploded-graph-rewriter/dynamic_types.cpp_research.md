# Research: sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/dynamic_types.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/dynamic_types.cpp`
- Purpose: HTML/dot rewriter test for dynamic type tables in exploded-graph output.
- Important symbols: trivial `struct S`, `new S`, `CHECK` rows for `HeapSymRegion` and dynamic type `S`.
- Integration/risk notes: ensures the post-processor preserves and renders dynamic-type metadata.
