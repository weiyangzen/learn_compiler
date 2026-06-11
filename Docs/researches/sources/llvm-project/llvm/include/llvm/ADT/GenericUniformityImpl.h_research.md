# Research: sources/llvm-project/llvm/include/llvm/ADT/GenericUniformityImpl.h

Source group: `group-006152-bd503d49b334`
Grouped report: `Docs/researches/groups/group-006152-bd503d49b334_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/GenericUniformityImpl.h`
- Purpose: out-of-line implementation of generic uniformity/divergence analysis, including control-induced divergence through sync dependence and cycle-exit temporal divergence.
- Important symbols: `ModifiedPostOrder` builds a cycle-aware traversal order; `GenericSyncDependenceAnalysis` caches per-branch `DivergenceDescriptor`s (`JoinDivBlocks`, `CycleDivBlocks`, `BlockLabels`); `DivergencePropagator` performs label propagation; `GenericUniformityAnalysisImpl` owns the main worklist, tracked uniform values, divergent terminators, assumed-divergent cycles, divergent-exit cycles, and temporal divergence records.
- Dependencies: tightly coupled to `GenericCycleInfo`, dominator trees, SSA context hooks, and optional `TargetTransformInfo`; uses CFG traversal, cycle exits, phi iteration, and debug printing extensively.
- Integration role: this is the analysis engine behind `GenericUniformityInfo`; it starts from target/IR-provided divergence seeds, propagates through data flow and control-flow joins, and records both definition-time and use-time divergence effects.
- Risks: comments explicitly say the analysis is not incrementally updatable and should not be preserved by transforms; several `FIXME`s remain around live-at-exit precision and phi/undef handling; irreducible control flow needs repeated propagation and conservative “assumed divergent” treatment.
- Study notes: follow the pipeline in this order: `ModifiedPostOrder::compute`, `DivergencePropagator::computeJoinPoints`, `analyzeControlDivergence`, then `compute()`’s worklist loop; the comments are unusually important because they explain the SSA-construction analogy and reducible/irreducible distinctions.
