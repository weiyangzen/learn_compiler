# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIMachineFunctionInfo.h

Source group: `group-006460-2d43fd62cb00`
Grouped report: `Docs/researches/groups/group-006460-2d43fd62cb00_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIMachineFunctionInfo.h`
- Purpose: central AMDGPU per-`MachineFunction` state definition. This header carries both MIR/YAML-serializable metadata (`llvm::yaml::SIMachineFunctionInfo`) and the in-memory backend stateful implementation (`llvm::SIMachineFunctionInfo`) used across lowering, regalloc, frame lowering, and scheduling-related passes.
- Important symbols:
  - `AMDGPUPseudoSourceValue` and `AMDGPUGWSResourcePseudoSourceValue`: target-specific pseudo memory objects; GWS is explicitly modeled as inaccessible-from-IR / non-aliasing.
  - YAML structs `SIArgument`, `SIArgumentInfo`, `SIMode`, `yaml::SIMachineFunctionInfo`: define MIR serialization for ABI argument placement, mode bits, occupancy, spill regs, reserved regs, scavenger FI, dynamic VGPR state, etc.
  - `SGPRSaveKind` and `PrologEpilogSGPRSaveRestoreInfo`: encode how callee-saved SGPRs are preserved (`scratch SGPR`, `VGPR lane`, `memory`).
  - Runtime `SIMachineFunctionInfo`: tracks ABI/user/system SGPR assignment, workgroup/workitem inputs, spill bookkeeping, WWM register handling, AGPR/VGPR spill mappings, occupancy, dynamic VGPR configuration, scratch/frame/stack-pointer ABI regs, and mode defaults.
- Dependencies/config:
  - Pulls in `AMDGPUArgumentUsageInfo.h`, `AMDGPUMachineFunctionInfo.h`, `GCNSubtarget.h`, `SIInstrInfo.h`, `SIModeRegisterDefaults.h`, MIR YAML mapping support, and target register metadata.
  - Uses LLVM ADTs heavily (`SmallVector`, `DenseMap`, `IndexedMap`, `SmallSetVector`, `MapVector`, `BitVector`, `SetVector`).
- Integration role:
  - This is the glue object shared by many AMDGPU backend passes. The YAML half preserves non-derivable state through MIR tests; the runtime half exposes APIs for ABI input assignment, spill strategy selection, whole-wave/WWM handling, occupancy limiting, and register reservation.
  - `MachineRegisterInfo::Delegate` callbacks (`MRI_NoteNewVirtualRegister`, `MRI_NoteCloneVirtualRegister`) suggest it annotates virtual registers as they are created/cloned.
- Risks / sharp edges:
  - `SIArgument` manually manages a tagged union with custom copy/assign/destructor; correctness depends on `IsRegister` transitions being handled exactly right.
  - Comments note MIR serialization gaps, e.g. `StackPtrOffsetReg` uses `AMDGPU::SP_REG` as a fallback because some state is not reconstructible from MIR alone.
  - Several data structures require ordering invariants (`PrologEpilogSGPRSpills` kept sorted, `MaskForVGPRBlockOps` indexed by VGPR block register).
  - WWM and spill state spans multiple passes; stale or inconsistent mappings would be hard to debug.
- Study notes:
  - Read this header as the contract for AMDGPU backend state. The most important clusters are: ABI arg descriptors, spill/PEI support, WWM bookkeeping, occupancy/dynamic VGPR state, and MIR serialization surface.
