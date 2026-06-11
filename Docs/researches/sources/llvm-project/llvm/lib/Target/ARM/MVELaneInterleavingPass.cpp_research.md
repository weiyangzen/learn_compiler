# Research: sources/llvm-project/llvm/lib/Target/ARM/MVELaneInterleavingPass.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MVELaneInterleavingPass.cpp`
- Purpose: IR-level MVE preparation pass that inserts shuffle-based lane interleaving around extend/truncation-heavy vector code so later lowering can use MVE top/bottom lane move instructions (`VMOVL*`/`VMOVN*`) efficiently.
- Core pass: `MVELaneInterleaving : FunctionPass`, enabled by `EnableInterleave` and requiring MVE integer ops in the subtarget.
- Main algorithm: `tryInterleave` starts from vector truncs or add reductions, walks the connected DAG of allowed vector ops/intrinsics, collects extend leaves, trunc sinks, reductions, and other leaf operands, then inserts input/output shuffles if the pattern is type-compatible and profitable.
- Profitability logic: `isProfitableToInterleave` avoids cases where loads/stores can already absorb extends/truncs cheaply, while preferring conversions that remove expensive FP extends or expose useful multiply patterns.
- Supported graph nodes: integer/fp extends and truncs, arithmetic/shifts/comparisons/selects, some math intrinsics (`abs`, min/max, saturating ops, `fma`, rounding ops), vector reduce add, and splat-like shuffles.
- Dependencies: TargetPassConfig/ARMSubtarget, IRBuilder, set vectors, intrinsic IDs.
- Integration role: transforms generic vector IR into a lane order better suited for MVE’s half-vector extension/narrowing instruction model before instruction selection.
- Risks: pattern acceptance is deliberately conservative; unsupported ops abort the whole candidate region. Correctness depends on the shuffle masks (`LeafMask`, `TruncMask`) and on assumptions about element counts/bitwidths. Profitability is heuristic, not cost-model-driven.
- Study notes: this pass is about data layout, not arithmetic changes. The key idea is “shuffle once around a whole blob” instead of emitting many per-op widen/narrow operations later.
