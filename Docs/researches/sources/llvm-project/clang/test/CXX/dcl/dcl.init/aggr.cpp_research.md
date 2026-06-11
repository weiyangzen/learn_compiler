# Research: sources/llvm-project/clang/test/CXX/dcl/dcl.init/aggr.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl/dcl.init/aggr.cpp`
Purpose: C++2c aggregate-initialization examples spanning designated initializers, base subobjects, default member initializers, arrays, nested arrays, unions, narrowing, excess elements, and recursive default-member-initializer pitfalls. Each `exN` namespace targets a distinct rule, often with `static_assert`s to pin resulting values. Integration is broad aggregate semantics coverage; the union cases and self-referential default member initializers in `ex8` are the most failure-prone corners.
