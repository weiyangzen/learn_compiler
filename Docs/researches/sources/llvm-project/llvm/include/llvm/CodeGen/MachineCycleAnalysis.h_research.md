# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineCycleAnalysis.h

Source group: `group-006175-d344c939420e`
Grouped report: `Docs/researches/groups/group-006175-d344c939420e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineCycleAnalysis.h`
- Purpose: exposes machine-level cycle analysis as a thin wrapper over generic cycle info, with both legacy and new-PM entry points.
- Important symbols: `MachineCycleInfo` derives from `GenericCycleInfo<MachineSSAContext>`; `MachineCycle` alias; legacy `MachineCycleInfoWrapperPass`; free helper `isCycleInvariant`; new-PM `MachineCycleAnalysis`; printer pass `MachineCycleInfoPrinterPass`.
- Dependencies/integration: built on `GenericCycleInfo`, `MachineSSAContext`, `MachineFunctionPass`, and `MachinePassManager`; intended as MIR CFG/SSA analysis infrastructure.
- Risks: correctness depends on SSA/context fidelity; the TODO explicitly says generic support is incomplete enough that `isCycleInvariant` remains machine-specific glue.
- Study notes: this file shows LLVM maintaining both pass-manager worlds in parallel; look for wrapper pass usage in older pipelines and `AnalysisInfoMixin` usage in newer ones.
