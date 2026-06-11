# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineModuleSlotTracker.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineModuleSlotTracker.h`
- Purpose: extends `ModuleSlotTracker` so MIR printing can include slot numbers for machine-only metadata.
- Important symbols: `MachineModuleSlotTracker` stores the current IR `Function`, optional `MachineFunction`, metadata slot bounds, and helper phases `processMachineFunctionMetadata`, `processMachineModule`, and `processMachineFunction`; `collectMachineMDNodes` exposes machine metadata collection.
- Dependencies: `function_ref`, IR `ModuleSlotTracker`, `MachineModuleInfo`, `MachineFunction`.
- Integration role: printing/debugging bridge that lets MIR dumps serialize metadata references consistently with both IR and machine-only nodes.
- Risks: metadata initialization is split across module/function/machine-function phases, so stale or partial initialization could produce unstable slot numbering if used incorrectly.
- Study notes: useful mainly when studying MIR printer/debug infrastructure or any code path that calls `MachineOperand::print` with a slot tracker.
