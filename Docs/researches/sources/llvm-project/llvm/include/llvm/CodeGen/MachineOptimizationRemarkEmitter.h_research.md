# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineOptimizationRemarkEmitter.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineOptimizationRemarkEmitter.h`
- Purpose: brings LLVM optimization-remark diagnostics to machine passes, including optional hotness.
- Important symbols: `DiagnosticInfoMIROptimization` derives from `DiagnosticInfoOptimizationBase` and adds a `MachineBasicBlock*` plus `MachineArgument` for pretty-printing whole `MachineInstr`s; derived remark classes cover applied, missed, and analysis remarks with pass-name-based enablement checks; `MachineOptimizationRemarkEmitter` emits remarks, computes hotness from `MachineBlockFrequencyInfo`, and exposes `allowExtraAnalysis`; both new-PM analysis and legacy pass wrappers exist.
- Dependencies: machine pass manager, `MachineFunctionPass`, IR diagnostics/function context, optional `MachineBlockFrequencyInfo`.
- Integration role: standard diagnostics service for MIR optimizations and missed-opportunity reporting.
- Risks: `emit` only builds remarks when some remark channel is enabled, so side effects inside remark-builder lambdas would be a bug; verbose messages are gated on hotness infrastructure being available.
- Study notes: valuable for passes like pipelining or LICM that want user-visible reasons; the pass-name regex filtering mirrors IR ORE behavior.
