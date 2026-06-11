# Research: sources/llvm-project/llvm/lib/CodeGen/EarlyIfConversion.cpp

Source group: `group-006277-51a990bc2a7b`
Grouped report: `Docs/researches/groups/group-006277-51a990bc2a7b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/EarlyIfConversion.cpp`
- Purpose: implements SSA-form machine-level early if-conversion, turning branch diamonds/triangles into speculative execution plus `select`, or predicated instruction sequences in the separate predicator pass.
- Important symbols/config: `SSAIfConv` owns CFG shape detection and rewrite; `PHIInfo` caches tail-phi/select latency data; CLI knobs `early-ifcvt-limit`, `stress-early-ifcvt`, `enable-early-ifcvt-data-dependent`, `early-ifcvt-max-steps`; statistics track seen/converted diamonds/triangles and branch predictability cases.
- Dependencies: heavily uses `TargetInstrInfo`/`TargetRegisterInfo`/`MachineRegisterInfo`, `MachineDominatorTree`, `MachineLoopInfo`, `MachineTraceMetrics`, `MachineBranchProbabilityInfo`, and `MachineOptimizationRemarkEmitter`; target hooks like `analyzeBranch`, `canInsertSelect`, `insertSelect`, `isPredicable`, `PredicateInstruction`, `isProfitableToIfCvt` drive legality/profitability.
- Integration role: `EarlyIfConverter` runs on post-order dominator traversal, repeatedly converts eligible heads and updates dom tree/loop info/trace metrics; `EarlyIfConverterPass` is the new-PM wrapper, `EarlyIfConverterLegacy` the legacy pass; `EarlyIfPredicator` is a distinct legacy pass using predication instead of speculation.
- Risks: legality is conservative around loads, regmasks, live-in physregs, and insertion-point clobbers; data-dependent branch handling only walks a bounded def-use chain in the head block and ignores cases across calls/blocks; CFG/PHI correctness depends on careful Tail/TBB/FBB rewriting and kill-flag cleanup.
- Study notes: follow `canConvertIf()` for shape recognition, `findInsertionPoint()` for physreg safety, `replacePHIInstrs()`/`rewritePHIOperands()` for SSA repair, and `shouldConvertIf()` for the trace/critical-path cost model.
