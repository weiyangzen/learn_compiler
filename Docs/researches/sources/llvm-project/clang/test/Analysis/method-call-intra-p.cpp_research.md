# Research: sources/llvm-project/clang/test/Analysis/method-call-intra-p.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/method-call-intra-p.cpp`
Purpose: intra-procedural regression for argument invalidation around const-qualified method parameters, including virtual dispatch. Important symbols are `InvalidateArgs::ttt`, `vttt`, and comparisons that would only dereference null if the analyzer incorrectly preserved equality after a call. Integration role: proves const/reference-aware invalidation reduces false positives in simple method calls.
