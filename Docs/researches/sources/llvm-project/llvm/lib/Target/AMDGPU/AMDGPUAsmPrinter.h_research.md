# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsmPrinter.h

Source group: `group-006430-4706f0cf7aa0`
Grouped report: `Docs/researches/groups/group-006430-4706f0cf7aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsmPrinter.h`
- Purpose: class declaration for the AMDGPU assembly printer and its AMDGPU-specific state.
- Important symbols/config:
  - Stateful fields: `CodeObjectVersion`, `ResourceUsage`, `RI`, `CurrentProgramInfo`, `HSAMetadataStream`, `DirectCallEdges`, `FunctionInfos`, disassembly buffers, `IsTargetStreamerInitialized`.
  - Core APIs: `runOnMachineFunction`, `doInitialization`, `doFinalization`, `emitFunctionBodyStart`, `emitGlobalVariable`, `emitAMDGPUInfo`, `validateMCResourceInfo`, `EmitProgramInfoSI`, `EmitPALMetadata`, `lowerConstant`, `emitInstruction`.
- Dependencies: `AsmPrinter` base class, `AMDGPUTargetStreamer`, `AMDGPUResourceUsageAnalysis`, `SIProgramInfo`, `MCResourceInfo`.
- Integration role: exposes the AMDGPU-specific hooks used by generic `AsmPrinter` flow and separates interface from the very large implementation file.
- Risks: several helpers are only meaningful with tightly-coupled implementation invariants, especially `CurrentProgramInfo`, `RI`, and late validation; consumers changing lifecycle order can easily break them.
- Study notes: use this header as a map of the implementation: initialization, per-function lowering, metadata/resource emission, then finalization.
