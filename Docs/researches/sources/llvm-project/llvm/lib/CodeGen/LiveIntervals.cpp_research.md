# Research: sources/llvm-project/llvm/lib/CodeGen/LiveIntervals.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveIntervals.cpp`
- Purpose: core machine-function liveness analysis for register allocation. It builds virtual-register intervals, physical register-unit ranges, and regmask interference data, and exposes both new-pass-manager and legacy pass entry points.
- Important symbols/configuration: `LiveIntervalsAnalysis::run`, `LiveIntervalsWrapperPass::runOnMachineFunction`, `LiveIntervals::analyze`, `computeVirtRegs`, `computeRegMasks`, `computeLiveInRegUnits`, `shrinkToUses`, `computeDeadValues`, `handleMove`, `repairIntervalsInRange`, `splitSeparateComponents`, `constructMainRangeFromSubranges`. Hidden flags: `precompute-phys-liveness` and `use-segment-set-for-physregs`.
- Dependencies: tightly coupled to `SlotIndexes`, `MachineDominatorTree`, `MachineRegisterInfo`, `TargetRegisterInfo`, `LiveIntervalCalc`, `VirtRegMap`, and statepoint/regmask machinery. Many routines assume `LICalc`, slot indexes, and dominance are current.
- Integration role: central substrate for linear-scan/regalloc-style passes. It supports interval construction, mutation after instruction motion/bundling, regmask queries, spill-weight helpers, and post-allocation kill/dead flag rebuilding.
- Risks: this file mutates both interval structures and MI flags; correctness depends on subtle slot semantics (`reg`, `dead`, `early-clobber`, block slots), exact PHI handling, and subregister lane tracking. `HMEditor` move logic is especially fragile because it incrementally rewrites segments in-place.
- Study notes: start with `analyze`, then `computeVirtRegInterval`/`computeRegUnitRange`, then the shrink path (`shrinkToUses` + `extendSegmentsToUses` + `computeDeadValues`), then the update path (`handleMove`, `repairIntervalsInRange`). The file is effectively the mutating API for interval-maintaining passes.
