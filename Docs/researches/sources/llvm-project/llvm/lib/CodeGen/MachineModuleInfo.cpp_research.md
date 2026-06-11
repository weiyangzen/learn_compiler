# Research: sources/llvm-project/llvm/lib/CodeGen/MachineModuleInfo.cpp

Source group: `group-006291-0e17ddb93ea9`
Grouped report: `Docs/researches/groups/group-006291-0e17ddb93ea9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineModuleInfo.cpp`
- Purpose: owns module-wide machine-codegen state, especially the mapping from IR `Function` to `MachineFunction`, target-specific machine module info, and backend diagnostic plumbing.
- Important symbols/configuration: `MachineModuleInfo::initialize/finalize`; constructors and move constructor; `getMachineFunction`, `getOrCreateMachineFunction`, `deleteMachineFunctionFor`, `insertFunction`; `FreeMachineFunction` pass; `MachineModuleInfoWrapperPass`; inline-asm diagnostic cookie extraction via `getLocCookie`.
- Dependencies: tied to `TargetMachine`, `MCContext`, `MachineFunction`, `TargetSubtargetInfo`, and LLVM diagnostic APIs (`DiagnosticInfoSrcMgr`). It also invokes target callbacks like `registerMachineRegisterInfoCallback`.
- Integration role: central allocator/lifecycle manager for `MachineFunction` objects during backend execution. Also wires backend/inline-asm source diagnostics back into `LLVMContext`.
- Risks: lifetime management is crucial; stale `LastRequest/LastResult` caches are reset on deletion but any external raw pointer retention would be unsafe. Diagnostic location cookies depend on metadata layout conventions from inline asm lowering.
- Study notes: read `getOrCreateMachineFunction` carefully; it shows when target-specific `MachineFunction` state is initialized and when MRI callbacks fire. The wrapper/analysis split matters for legacy vs new pass managers.
