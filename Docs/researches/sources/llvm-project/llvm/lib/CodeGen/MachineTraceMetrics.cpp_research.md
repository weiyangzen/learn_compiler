# Research: sources/llvm-project/llvm/lib/CodeGen/MachineTraceMetrics.cpp

Source group: `group-006295-18af291c5a5d`
Grouped report: `Docs/researches/groups/group-006295-18af291c5a5d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineTraceMetrics.cpp`
- Purpose: computes per-trace machine scheduling/resource metrics, including instruction counts, processor resource usage, instruction depth/height, and critical-path estimates through selected traces.
- Important symbols: top-level analysis/pass wrappers (`MachineTraceMetricsAnalysis`, verifier, legacy wrapper). `MachineTraceMetrics` stores fixed per-block info and lazily built `Ensemble`s. Two trace strategies are implemented here: `MinInstrCountEnsemble` and `LocalEnsemble`. Core mechanics include `getResources`, `computeTrace`, `computeInstrDepths`, `computeInstrHeights`, `computeCrossBlockCriticalPath`, and invalidation/verification logic.
- Dependencies: requires `MachineLoopInfo`, sched-model data (`TargetSchedModel`, `MCSchedClassDesc`), register/machine instruction metadata, CFG traversals, and regunit tracking for physical-register dependencies. The analysis invalidates on non-CFG-preserving MIR changes unless explicitly preserved.
- Integration role: serves downstream machine scheduling / optimization passes that need trace-local cost models rather than whole-function metrics. It combines CFG trace selection with latency/resource accounting and data-dependency analysis.
- Risks: correctness depends on loop-aware traversal restrictions and the assumption that non-natural cycles are excluded by visited-set logic. Comments explicitly note limitations around physreg tracking across precomputed trace fragments and TODOs about hashing more resource/block properties. Results are lazy and cache-heavy, so passes mutating MIR must invalidate the right blocks/analyses.
- Study notes: separate the model into three layers: fixed block resources, trace-shape selection, and per-instruction depth/height. `TraceBlockInfo` carries both structural trace links (`Pred`/`Succ`) and computed metrics; `Cycles` maps per-instruction depth/height only after corresponding phases run.
