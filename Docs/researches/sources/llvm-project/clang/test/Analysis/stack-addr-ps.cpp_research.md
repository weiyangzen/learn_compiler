# Research: sources/llvm-project/clang/test/Analysis/stack-addr-ps.cpp

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/stack-addr-ps.cpp`
Purpose: extensive C++ stack-escape suite covering references, temporaries, lambdas, nested aggregates, arrays, globals/statics/params, and direct/indirect leaks through many container shapes. Important symbols are the many `leaking_via_*` namespaces plus analyzer dumps for origin-region limitations. Integration role is deep coverage of origin tracking and caller-variable wording; risks include known false negatives across heap/invented-pointer crossings and early-reclaim limitations explicitly documented.
