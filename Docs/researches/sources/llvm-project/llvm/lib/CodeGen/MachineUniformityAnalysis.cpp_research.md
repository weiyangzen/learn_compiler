# Research: sources/llvm-project/llvm/lib/CodeGen/MachineUniformityAnalysis.cpp

Source group: `group-006295-18af291c5a5d`
Grouped report: `Docs/researches/groups/group-006295-18af291c5a5d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineUniformityAnalysis.cpp`
- Purpose: specializes generic uniformity/divergence analysis for MIR SSA, classifying registers/instructions as uniform or divergent and tracking temporal divergence across machine cycles.
- Important symbols: template specializations for `GenericUniformityAnalysisImpl<MachineSSAContext>` define MIR-specific behavior: `initialize`, `hasDivergentDefs`, `markDefsDivergent`, `pushUsers`, `usesValueFromCycle`, `propagateTemporalDivergence`, `isDivergentUse`, and `isCustomUniform` (currently unreachable). `computeMachineUniformityInfo` is the main construction helper.
- Dependencies: built on `GenericUniformityImpl`, `MachineSSAContext`, `MachineCycleInfo`, `MachineDominatorTree`, `MachineRegisterInfo`, `TargetInstrInfo`, target register-bank info, and `TargetTransformInfo` for `hasBranchDivergence`.
- Integration role: bridges target-level uniformity metadata (`TargetInstrInfo::getValueUniformity`, `TRI.isUniformReg`) into a machine-level dataflow analysis. Both new PM and legacy PM printer/analysis passes are provided.
- Risks: physical-register handling is conservative and incomplete in at least one place: `usesValueFromCycle` currently returns `true` for any physical-register use, marked by FIXME. The legacy pass also hardcodes branch divergence to `true` because `-run-pass` may not provide real TTI, so legacy results can differ from new-PM results.
- Study notes: initialization pre-seeds all defs, including physical registers, into `UniformValues` to avoid false divergence reports because physical defs are not otherwise analyzed. Target hooks are central: `ValueUniformity::AlwaysUniform/NeverUniform` can override generic dataflow before propagation begins.
