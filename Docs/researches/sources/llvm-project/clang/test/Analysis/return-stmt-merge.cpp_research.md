# Research: sources/llvm-project/clang/test/Analysis/return-stmt-merge.cpp

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/return-stmt-merge.cpp`
Purpose: ordering regression ensuring analyzer paths from two distinct `return` statements are not merged too early. Specifically, `check::LiveSymbols` should run the same number of times along either branch before the call to `foo()` completes.

Important symbols/configuration: `debug.AnalysisOrder` emits `PreCall`, `PostCall`, and `LiveSymbols` events; `FileCheck` asserts the exact sequence. `foo()` has an `if/else` with two returns, and `bar()` calls it.

Dependencies/integration role: depends on debug checker instrumentation rather than bug-finding checkers. It guards CFG/ExplodedGraph bookkeeping around return evaluation and path joining.

Risks/study notes: extremely brittle to instrumentation order changes. The key invariant is not user-visible semantics but internal event sequencing around return statements.
