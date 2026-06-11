# Research: sources/llvm-project/llvm/lib/CodeGen/MachineFunctionAnalysis.cpp

Source group: `group-006290-4f74a99ddbba`
Grouped report: `Docs/researches/groups/group-006290-4f74a99ddbba_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineFunctionAnalysis.cpp`
- Purpose: new-pass-manager analysis that creates and owns a `MachineFunction` for an IR `Function`, plus a cleanup pass that frees it.
- Important symbols/configuration: `MachineFunctionAnalysis::run`; nested `Result` wrapper with custom invalidation; `FreeMachineFunctionPass`.
- Dependencies: `MachineModuleInfo`, `TargetMachine`, `TargetSubtargetInfo`, IR `Function`.
- Integration role: bridge from IR pass pipelines into MIR construction under the new PM; initializes target-specific `MachineFunctionInfo` and invokes the target MRI callback.
- Risks: relies on `MachineModuleAnalysis` being cached through the module proxy; invalidation is intentionally sticky unless explicitly cleared, so pipeline authors must run `FreeMachineFunctionPass` or clear the analysis when done.
- Study notes: this file is small but important for ownership semantics: `MachineFunction` is analysis state, not a transient local.
