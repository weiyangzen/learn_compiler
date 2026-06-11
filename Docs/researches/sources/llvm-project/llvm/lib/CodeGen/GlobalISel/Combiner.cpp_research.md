# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/Combiner.cpp

Source group: `group-006278-38e377a92d34`
Grouped report: `Docs/researches/groups/group-006278-38e377a92d34_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/Combiner.cpp`
Purpose: common GlobalISel generic combiner driver. It manages worklist iteration, observer wiring, optional CSE-aware building, DCE, and fixed-point iteration over machine instructions while delegating actual combine rules to `tryCombineAll`.

Important symbols/configuration:
- `GICombinerOptionCategory`: command-line option bucket for enabling/disabling combiner rules; names only available in debug builds.
- `Combiner::WorkListMaintainer` and `WorkListMaintainerImpl<Lvl>`: observer-backed glue between MIR mutations and worklist maintenance. `ObserverLevel` controls behavior:
  - `Basic`: immediate reinsertion only.
  - `DCE`: deferred processing plus dead-code cleanup.
  - `SinglePass`: additionally requeues users and defs for localized propagation.
- Mutation callbacks: `erasingInstr`, `createdInstr`, `changingInstr`, `changedInstr`, plus deferred `appliedCombine()` processing.
- `tryDCE`: trivial-dead check plus debug-info salvage before erase.
- `combineMachineInstrs`: top-level iterative fixed-point driver with initial RPOT-like worklist population, optional first-iteration full DCE, observer installation, and per-function iteration statistics.

Dependencies visible here:
- GlobalISel infrastructure: `Combiner.h`, `CombinerInfo`, `GISelChangeObserver`, `GISelWorkList`, `MachineIRBuilder`, `CSEMIRBuilder`, `CSEInfo`, `GISelValueTracking`.
- CFG traversal and bookkeeping: `post_order`, `SetVector`, `Statistic`.
- Diagnostics/remarks: `MachineOptimizationRemarkEmitter`, `Debug`.

Integration role:
- This is the generic engine used by concrete GlobalISel combiners. It does not encode combine rules itself; it ensures rules can mutate MIR safely while preserving worklist consistency and optional CSE state.
- It sits after/between other GlobalISel stages and can stop early when instruction selection has already failed (`hasFailedISel()`).

Risks:
- Observer correctness is critical. Missing change notifications can leave `CSEInfo` inconsistent; debug-only verification at the end explicitly checks this.
- `changingInstr` intentionally overapproximates lost uses; that is safe but may increase redundant work.
- Deferred insertion/DCE ordering is subtle and designed to preserve top-down processing and valid block split points; careless edits can destabilize convergence or miss combines.
- Full DCE policy depends on `ObserverLvl` and iteration count; behavior differences between modes can hide phase-ordering issues.

Study notes:
- `combineMachineInstrs` is the main entry and best starting point; it explains iteration, worklist construction, observer installation, and stop conditions.
- Then read `WorkListMaintainerImpl` by observer level to understand how combine-induced MIR edits feed back into later worklist processing.
- The use of reverse instruction order inside post-order block traversal is deliberate: combined with `pop_back_val`, it yields top-down RPOT processing.
- The file is infrastructure-heavy; the actual optimization semantics live elsewhere in per-target or rule-specific combiner code.
