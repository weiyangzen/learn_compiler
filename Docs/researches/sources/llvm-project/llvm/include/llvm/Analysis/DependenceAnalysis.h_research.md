# Research: sources/llvm-project/llvm/include/llvm/Analysis/DependenceAnalysis.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/DependenceAnalysis.h`
- Purpose: main memory dependence analysis API, implementing classic dependence-testing machinery over subscripts and loop nests.
- Important symbols: `Dependence`, `FullDependence`, `DependenceInfo::depends`, nested `DVEntry` direction/distance encoding, many private ZIV/SIV/RDIV/MIV tests, and delinearization helpers `tryDelinearize*`.
- Dependencies: `ScalarEvolution`, `LoopInfo`, `AAResults`, `SCEVUnionPredicate`, `Instruction`, legacy/new PM pass wrappers.
- Integration role: central query object for pairwise memory-reference dependence; richer `FullDependence` exposes loop levels, same-iteration-space-and-depth (“SameSD”) levels, direction vectors, distances, normalization, and runtime assumptions.
- Risks/study notes: this interface is large and analysis-heavy. Much of the complexity is in private helpers, so the header is valuable mostly for data model and algorithm taxonomy. Runtime-assumption handling is explicit; callers must decide whether to accept speculative dependences under generated checks.
