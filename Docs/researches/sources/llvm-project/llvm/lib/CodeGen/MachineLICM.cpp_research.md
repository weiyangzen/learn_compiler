# Research: sources/llvm-project/llvm/lib/CodeGen/MachineLICM.cpp

Source group: `group-006291-0e17ddb93ea9`
Grouped report: `Docs/researches/groups/group-006291-0e17ddb93ea9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineLICM.cpp`
- Purpose: machine-level loop invariant code motion, with separate pre-regalloc and post-regalloc strategies. It hoists safe invariant instructions from loops into preheaders and can CSE hoisted instructions against preheader code.
- Important symbols/configuration: CLI knobs `AvoidSpeculation`, `HoistCheapInsts`, `HoistConstStores`, `HoistConstLoads`, `BlockFrequencyRatioThreshold`, `DisableHoistingToHotterBlocks`; core engine `MachineLICMImpl`; candidate filtering via `IsLICMCandidate`, `IsLoopInvariantInst`, `IsProfitableToHoist`; load unfolding in `ExtractHoistableLoad`; CSE support with `CSEMap`, `LookForDuplicate`, `EliminateCSE`; preheader creation via `getOrCreatePreheader`.
- Dependencies: relies on `MachineLoopInfo`, `MachineDominatorTree`, `MachineBlockFrequencyInfo`, `AAResults`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetLowering`, `TargetSchedModel`, and `MachineInstr` legality helpers like `isSafeToMove`, `isDereferenceableInvariantLoad`, `mayAlias`.
- Integration role: sits after instruction selection/lowering to hoist machine-specific invariants not exposed at IR level. Pre-RA mode models virtual-register pressure; post-RA mode reasons about physical reg units, spill slots, and live-ins.
- Risks: profitability is heuristic-heavy; speculation and hotness gating can materially change behavior; physical-register safety post-RA is conservative but still subtle; CSE after hoisting requires register-class compatibility and correct duplicate detection; load hoisting depends on memoperands and loop-exit dominance.
- Study notes: read in this order: candidate legality, profitability/reg-pressure model, hoisting mechanics, then CSE/load-unfolding. Compare pre-RA and post-RA paths because they solve different hazards.
