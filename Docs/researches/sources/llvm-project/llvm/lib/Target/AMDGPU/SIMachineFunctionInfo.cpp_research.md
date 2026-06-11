# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIMachineFunctionInfo.cpp

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIMachineFunctionInfo.cpp`
Purpose: implementation of AMDGPU machine-function-level state and policies: argument/register assignments, occupancy/resource attributes, spill bookkeeping, WWM support, MIR YAML serialization, and register-allocation side metadata.

Important symbols/configuration:
- Global hidden option `amdgpu-mfma-vgpr-form` initializes static `SIMachineFunctionInfo::MFMAVGPRForm`.
- Constructor populates execution/resource state from `Function` attributes and `GCNSubtarget`: workgroup/workitem IDs, implicit args, flat scratch, AGPR allocation hints, dynamic VGPR block size, occupancy, entry/non-entry calling-convention behavior, special registers like `FrameOffsetReg`, `StackPtrOffsetReg`, `ScratchRSrcReg`.
- Argument register allocators: `addPrivateSegmentBuffer`, `addDispatchPtr`, `addQueuePtr`, `addKernargSegmentPtr`, `addDispatchID`, `addFlatScratchInit`, `addPrivateSegmentSize`, `addImplicitBufferPtr`, `addLDSKernelId`, `addPreloadedKernArg`.
- WWM / spill state: `allocateWWMSpill`, `splitWWMSpillRegisters`, `shiftWwmVGPRsToLowestRange`.
- SGPR spill-to-VGPR/AGPR allocation: `allocateVirtualVGPRForSGPRSpills`, `allocatePhysicalVGPRForSGPRSpills`, `allocateSGPRSpillToVGPRLane`, `allocateVGPRSpillToAGPR`, `removeDeadFrameIndices`, `getScavengeFI`.
- Register numbering helpers: `getNextUserSGPR`, `getNextSystemSGPR`.
- Virtual-register flag hooks: `MRI_NoteNewVirtualRegister`, `MRI_NoteCloneVirtualRegister`.
- MIR/YAML support: `yaml::SIMachineFunctionInfo` conversion, `convertArgumentInfo`, `initializeBaseYamlFields`.

Dependencies:
- Heavy coupling to `GCNSubtarget`, `SIRegisterInfo`, `SITargetLowering`, machine frame/register info, MIR parser/YAML support, AMDGPU IR attribute helpers.
- Many policies derive directly from calling convention and subtarget feature checks.

Integration role:
- Central per-function state object consulted and mutated by many AMDGPU passes, especially spill lowering and WWM handling.
- Encodes both frontend-derived ABI/resource information and backend-generated spill/reservation metadata.
- Supports MIR round-trip via YAML serialization/deserialization.

Risks:
- This file mixes many concerns: ABI argument mapping, occupancy/resource tracking, spill allocation, MIR parsing. Cross-feature interactions can be subtle.
- Several behaviors are conditional on entry-vs-non-entry, calling convention, flat scratch mode, chain-call semantics, and shader stage; these branches are easy to regress.
- Spill bookkeeping mutates frame indices and reserved-register sets; downstream passes depend on those tables staying consistent.
- Some allocation methods return partial success/failure and update multiple side tables (`SpillVGPRs`, `WWMReservedRegs`, live-ins), so error handling paths deserve close review.

Study notes:
- For backend pipeline study, the most relevant parts here are spill/WWM helpers used by `SILowerSGPRSpills` and `SILowerWWMCopies`.
- For ABI/resource study, the constructor and `add*` methods show how SGPR system/user inputs are assigned.
- YAML helpers show which fields are considered stable machine-function state for MIR serialization.
