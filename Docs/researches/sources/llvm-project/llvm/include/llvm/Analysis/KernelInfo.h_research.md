# Research: sources/llvm-project/llvm/include/llvm/Analysis/KernelInfo.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/KernelInfo.h`
- Purpose: declares a printer pass for GPU-kernel-related function properties.
- Important symbols: `KernelInfoPrinter`, stored `TargetMachine *TM`, `run(Function&, FunctionAnalysisManager&)`.
- Dependencies: new-PM function pass API and target-machine abstraction.
- Integration role: emits remarks/reporting tied to kernel analysis, keyed by target information.
- Risks: target-dependent behavior is implied by raw `TargetMachine*`; nullability/ownership rules are not expressed here.
- Study notes: points to `llvm/docs/KernelInfo.rst` for semantics; this header is just the pass surface.
