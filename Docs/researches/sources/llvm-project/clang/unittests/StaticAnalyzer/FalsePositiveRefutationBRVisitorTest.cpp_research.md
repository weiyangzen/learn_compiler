# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/FalsePositiveRefutationBRVisitorTest.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/FalsePositiveRefutationBRVisitorTest.cpp`
- Purpose: tests false-positive refutation via bug-report visitor cross-checking with Z3 under lazy assumption mode.
- Important symbols: `FalsePositiveGenerator` checker, handlers `reachedWithContradiction`, `reachedWithNoContradiction`, `reportIfCanBeTrue`, and analyzer args toggling `eagerly-assume=false` and `crosscheck-with-z3=true`.
- Dependencies/integration: requires `LLVM_WITH_Z3`; runs full analyzer and compares diagnostics with and without cross-checking.
- Risks/study notes: the core invariant is that infeasible bug paths created or refined at/after the error node should be suppressed. This is high-value for analyzer report quality and solver integration.
