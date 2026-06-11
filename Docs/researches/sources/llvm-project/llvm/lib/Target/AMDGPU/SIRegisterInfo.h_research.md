# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIRegisterInfo.h

Source group: `group-006462-732e48893ad3`
Grouped report: `Docs/researches/groups/group-006462-732e48893ad3_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIRegisterInfo.h`

Declares `SIRegisterInfo`, the AMDGPU-specific `TargetRegisterInfo` implementation, plus the main API surface used by instruction selection, register allocation, prolog/epilog insertion, and spill lowering.

Important symbols and configuration:
- Core state:
  - `const GCNSubtarget &ST`
  - `bool SpillSGPRToVGPR`
  - `bool isWave32`
  - `BitVector RegPressureIgnoredUnits`
  - static lookup tables `RegSplitParts` and `SubRegFromChannelTable`
- `SpilledReg`: small value type describing a spill location in a VGPR lane.
- Public APIs cluster into:
  - register reservation/preservation: `getReservedRegs`, `getCalleeSavedRegs`, `getCallPreservedMask`, `getNoPreservedMask`
  - frame/base-pointer and scavenging policy: `getFrameRegister`, `hasBasePointer`, `shouldRealignStack`, `requiresRegisterScavenging`, `materializeFrameBaseRegister`, `resolveFrameIndex`, `eliminateFrameIndex`
  - spill lowering: `buildSpillLoadStore`, `buildVGPRSpillLoadStore`, `spillSGPR`, `restoreSGPR`, `spillEmergencySGPR`, `eliminateSGPRToVGPRSpillFrameIndex`
  - class/typing queries: `getVGPRClassForBitWidth`, `getAGPRClassForBitWidth`, `getVectorSuperClassForBitWidth`, `getEquivalent*Class`, `getCompatibleSubRegClass`, `getRegClassForSizeOnBank`
  - classification helpers: `isSGPRClass`, `isVGPRClass`, `isAGPRClass`, `hasVGPRs`, `hasAGPRs`, `hasSGPRs`, `isVectorRegister`, `isUniformReg`
  - pressure/allocation helpers: `getRegPressureLimit`, `getRegAllocationHints`, `getRegUnitPressureSets`, `findUnusedRegister`
  - misc ABI/backend helpers: `getVCC`, `getExec`, `getReturnAddressReg`, `getAll*RegMask`, `getNumUsedPhysRegs`, `getVRegFlagsOfReg`

Dependencies and integration:
- Includes generated `AMDGPUGenRegisterInfo.inc` and `SIDefines.h`; this class sits on top of TableGen-generated register metadata.
- Forward-declares LLVM codegen types instead of including them all, so the header is the narrow integration contract between AMDGPU register policy and the rest of codegen.
- `SGPRSpillBuilder` is only forward-declared here; its implementation remains private to the `.cpp`.

Risks and design notes:
- Many helpers encode AMDGPU-specific invariants directly in the interface, especially around bank/class equivalence and aligned tuple handling; callers must choose the right “equivalent” class for the phase they are in.
- The comment on `isDivergentRegClass` explicitly documents a known approximation: SGPR class alone is not enough to decide uniformity for `i1` values like `VCC`.
- API breadth signals that this class owns both declarative register metadata interpretation and imperative spill/addressing lowering, which makes it high-impact for backend regressions.

Study notes:
- Use this header as the map before reading the `.cpp`.
- The most important conceptual groups are: reservation/preservation, frame-index handling, spill lowering, class conversion, and pressure/allocation heuristics.
- The inline class predicates (`isSGPRClass`, `hasVGPRs`, etc.) are the vocabulary the rest of AMDGPU codegen uses to reason about register banks and tuple classes.
