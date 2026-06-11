# Research: sources/llvm-project/llvm/lib/CodeGen/MachineStripDebug.cpp

Source group: `group-006295-18af291c5a5d`
Grouped report: `Docs/researches/groups/group-006295-18af291c5a5d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineStripDebug.cpp`
- Purpose: removes MIR debug instructions and debug locations, mainly to keep debugify-based tests from perturbing MIR output.
- Important symbols/configuration: hidden option `mir-strip-debugify-only` defaults to stripping only when module metadata `llvm.debugify` exists. Core logic is `stripDebugMachineModuleImpl`, shared by legacy and new PM passes.
- Dependencies: works at module scope, traversing `MachineFunction`s via `MachineModuleInfoWrapperPass` in legacy PM or `MachineFunctionAnalysis` in new PM. Also calls `stripDebugifyMetadata(M)` from `Debugify`.
- Integration role: utility/testing pass rather than a performance optimization. It preserves CFG and machine-module analysis where possible while normalizing away debug artifacts.
- Risks: intentionally incomplete for one corner case: debug instructions with only one operand are preserved because of an AArch64-specific invalid `DBG_VALUE $lr` dependency noted in the FIXME. That means “strip all debug” is not literally true in current behavior.
- Study notes: the pass removes both standalone debug instrs and `DebugLoc` attachments on non-debug instructions. The `OnlyDebugified` gate is the main behavioral switch.
