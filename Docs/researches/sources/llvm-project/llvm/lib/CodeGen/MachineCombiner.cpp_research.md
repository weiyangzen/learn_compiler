# Research: sources/llvm-project/llvm/lib/CodeGen/MachineCombiner.cpp

Source group: `group-006289-608d39e80ddc`
Grouped report: `Docs/researches/groups/group-006289-608d39e80ddc_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineCombiner.cpp`
- Purpose: target-driven machine instruction combining on SSA code, using trace/scheduling metrics to avoid worsening critical-path depth or resource pressure, with special cases for loop throughput and code size.
- Important symbols/config: `MachineCombiner`, `combineInstructions`, `getDepth`, `getLatency`, `improvesCriticalPathLen`, `preservesResourceLen`, `insertDeleteInstructions`; hidden knobs `machine-combiner-inc-threshold`, `machine-combiner-dump-subst-intrs`, `machine-combiner-verify-pattern-order`.
- Dependencies: strong target coupling through `TargetInstrInfo`, `TargetSchedModel`, `MachineTraceMetrics`, `MachineLoopInfo`, `RegisterClassInfo`, optional `LazyMachineBlockFrequencyInfo`/`ProfileSummaryInfo`.
- Integration role: for each instruction, asks target hooks for candidate patterns and replacement sequences (`getMachineCombinerPatterns`, `genAlternativeCodeSequence`, `finalizeInsInstrs`), then accepts the first sequence that satisfies throughput/size/path/resource objectives and updates trace data incrementally when blocks are large.
- Risks: only the first profitable pattern is applied, so target pattern ordering matters; incremental trace updates leave only prefix depth data accurate until invalidation; profitability checks depend on schedule-model fidelity; register-pressure reduction is currently a stub that returns `true`.
- Study notes: the pass is mostly a policy shell around target hooks; the LLVM-owned logic is in evaluating alternative sequences against trace depth, latency slack, and resource length.
