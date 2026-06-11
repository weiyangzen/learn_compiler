# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachinePassManager.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachinePassManager.h`
- Purpose: defines machine-function pass-manager support for the new pass manager, including analysis proxies and property tracking.
- Important symbols: `MFPropsModifier` is RAII that verifies required `MachineFunctionProperties`, clears properties on entry, and sets properties on exit based on pass traits; module/function proxies expose `MachineFunctionAnalysisManager`; `FunctionAnalysisManagerMachineFunctionProxy` exposes outer IR function analyses to machine passes; `FunctionToMachineFunctionPassAdaptor` runs a machine pass from the IR function pipeline; `MachineFunctionPassManager` aliases `PassManager<MachineFunction>`.
- Dependencies: function extras, `MachineFunction`, `MachineFunctionAnalysisManager`, IR pass manager internals, error support.
- Integration role: backbone of the new machine-pass pipeline and cross-IR-unit analysis plumbing.
- Risks: property enforcement is debug-only verification plus RAII mutation, so incorrect `getRequired/Set/ClearedProperties` declarations cause hard-to-debug pipeline bugs; invalidation rules across module/function/machine levels are subtle and spread across proxy types.
- Study notes: this file explains how MIR avoids IR adaptor nesting while still borrowing IR analyses; follow `MFPropsModifier` when studying pass preconditions like `NoVRegs`.
