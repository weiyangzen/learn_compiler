# Research: sources/llvm-project/clang/test/SemaCXX/operator-arrow-temporary.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/operator-arrow-temporary.cpp`
Ensures `operator->` on a temporary-returning proxy still instantiates the proxy destructor and surfaces its errors. `Lock<-1>` intentionally has an invalid destructor body. Integration is temporary materialization / lifetime semantics during arrow-operator rewriting.
