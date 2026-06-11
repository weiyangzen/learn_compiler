# Research: sources/llvm-project/clang/test/CodeGenCXX/stack-reuse.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/stack-reuse.cpp`
Covers stack-slot reuse when object lifetimes are disjoint, for RVO temporaries, named temporaries, and automatic objects of two sizes. `S_small`, `S_large`, and `Combiner` are the main fixtures; `FileCheck` verifies repeated `lifetime.start/end` around the same conceptual slot and also checks a case where distinct `Combiner` allocas are still needed. The threshold-size comments make this useful when auditing historical stack reuse heuristics or ABI-size rounding effects.
