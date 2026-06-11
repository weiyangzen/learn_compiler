# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCTargetDesc.h

Source group: `group-006452-d370a8f1b00d`
Grouped report: `Docs/researches/groups/group-006452-d370a8f1b00d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/MCTargetDesc/AMDGPUMCTargetDesc.h`
- Purpose: public MC-target declaration surface for AMDGPU-specific code emitter/backend/object-writer factories and MC instruction analysis.
- Important symbols: `AMDGPUDwarfFlavour`, `createGCNMCRegisterInfo`, `createAMDGPUMCCodeEmitter`, `createAMDGPUAsmBackend`, `createAMDGPUELFObjectWriter`, and `AMDGPU::AMDGPUMCInstrAnalysis`.
- Dependencies: LLVM MC interfaces plus generated enum headers (`AMDGPUGenRegisterInfo.inc`, `AMDGPUGenInstrInfo.inc`, `AMDGPUGenSubtargetInfo.inc`).
- Integration role: included by other AMDGPU MC components and external users needing target-specific MC construction APIs.
- Risks/study notes: `AMDGPUMCInstrAnalysis` carries mutable per-stream state (`VgprMSBs`), so consumers must call `resetState()` between independent decode streams.
