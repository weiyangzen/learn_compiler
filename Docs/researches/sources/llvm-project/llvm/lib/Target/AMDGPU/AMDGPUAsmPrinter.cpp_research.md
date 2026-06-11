# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsmPrinter.cpp

Source group: `group-006430-4706f0cf7aa0`
Grouped report: `Docs/researches/groups/group-006430-4706f0cf7aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUAsmPrinter.cpp`
- Purpose: main AMDGPU `AsmPrinter` implementation for both textual assembly and object emission. It owns late target-streamer initialization, per-function resource emission, HSA/PAL metadata emission, and AMDGPU-specific ELF side sections.
- Important symbols/config:
  - Pass registration: `LLVMInitializeAMDGPUAsmPrinter`, `createAMDGPUAsmPrinterPass`.
  - Lifecycle: `doInitialization`, `emitStartOfAsmFile`, `runOnMachineFunction`, `emitFunctionBodyStart`, `endFunction`, `emitEndOfAsmFile`, `doFinalization`.
  - Resource/program state: `CurrentProgramInfo`, `RI` (`MCResourceInfo`), `getSIProgramInfo`, `validateMCResourceInfo`, `createOccupancy`.
  - ABI/object metadata: `getAmdhsaKernelDescriptor`, `getAmdKernelCode`, `EmitProgramInfoSI`, `EmitPALMetadata`, `emitAMDGPUInfo`, `collectCallEdge`, `emitDVgprSymbol`.
- Dependencies: `GCNSubtarget`, `SIMachineFunctionInfo`, `AMDGPUResourceUsageAnalysis`, `AMDGPUTargetStreamer`, `HSAMD::MetadataStreamer`, `AMDGPUMCExpr`, `MCKernelDescriptor`, ELF/MC streamer APIs. Most decisions branch on target OS (`AMDHSA`, `AMDPAL`, non-HSA/Mesa-like paths) and code object version.
- Integration role: this is the final backend stage translating machine-function/resource facts into emitted symbols, notes, descriptors, comments, and AMDGPU-specific sections like `.amdgpu.info`, `.AMDGPU.gpr_maximums`, `.AMDGPU.csdata`, `.AMDGPU.disasm`.
- Risks:
  - Heavy use of deferred `MCExpr` evaluation means correctness depends on finalization ordering.
  - Module/function target ID consistency checks (`xnack`, `sramecc`) can reject mixed settings late.
  - Object-linking mode deliberately defers some cross-function resource validation to the linker; non-object-linking validates locally.
  - Many OS/generation/version-specific branches make behavioral drift easy when adding new subtargets.
- Study notes: start from `runOnMachineFunction`, then trace how `RI.gatherResourceInfo` feeds `getSIProgramInfo`, how entry functions differ from callable functions, and how finalization emits aggregated info/call-graph metadata.
