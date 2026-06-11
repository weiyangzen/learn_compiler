# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineTraceMetrics.h

Source group: `group-006177-07a027578930`
Grouped report: `Docs/researches/groups/group-006177-07a027578930_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineTraceMetrics.h`
- Purpose: analysis computing trace-based critical-path and resource-height estimates for machine code on superscalar CPUs.
- Important symbols: `MachineTraceMetrics`, `FixedBlockInfo`, `TraceBlockInfo`, `InstrCycles`, nested `Trace` and `Ensemble` abstractions, `MachineTraceStrategy`, new-PM `MachineTraceMetricsAnalysis`, verifier pass, and legacy wrapper pass.
- Dependencies: machine CFG/loop info, `TargetSchedModel`, `MachineRegisterInfo`, sparse sets for live reg units, machine pass manager and legacy pass manager.
- Integration role: shared analysis for passes such as machine combiner/scheduling decisions that need more than per-block local latency/resource estimates.
- Risks: caching and invalidation are complex (`invalidate`, per-block/per-trace partial recomputation); trace choice is heuristic; depth/height validity flags mean consumers must respect analysis state.
- Study notes: conceptually separate fixed block resources from trace-specific depth/height/cycles; `Ensemble` owns caching and trace construction, `Trace` is the lightweight query handle.
