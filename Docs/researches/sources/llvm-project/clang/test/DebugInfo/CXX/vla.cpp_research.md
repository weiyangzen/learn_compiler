# Research: sources/llvm-project/clang/test/DebugInfo/CXX/vla.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/vla.cpp`
Checks debug representation of VLAs and pointers to arrays-of-unknown-bound: unsized subranges use `count: -1`, and local VLA extents are materialized via artificial locals like `__vla_expr0`. It is a good study case for how runtime array bounds are threaded into debug metadata.
