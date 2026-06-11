# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TargetPassConfig.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetPassConfig.h`
Purpose: declares the main legacy codegen pipeline configuration object, `TargetPassConfig`, which owns pass ordering, target overrides, and start/stop slicing of the codegen pipeline. Important symbols/configuration: `IdentifyingPassPtr` abstracts either `AnalysisID` or concrete `Pass *`; pipeline control fields (`StartBefore/After`, `StopBefore/After`, instance counts, `Started/Stopped`); target policy toggles like `EnableTailMerge`, `EnableSinkAndFold`, `RequireCodeGenSCCOrder`; and the many extension hooks (`addIRPasses`, `addInstSelector`, `addMachineSSAOptimization`, `addPreEmitPass2`, etc.). Dependencies are pass-manager APIs, `TargetMachine`, and optional new-PM bridge via `registerCodeGenCallback` / `PassInstrumentationCallbacks`. Integration role: this is the top-level target customization point for the code generator’s pass sequence. Risks/study notes: it mixes legacy PM concepts with newer PM bridge points, so call paths can be subtle; start/stop slicing and pass substitution are especially sensitive because they alter global pipeline semantics without local visibility.
