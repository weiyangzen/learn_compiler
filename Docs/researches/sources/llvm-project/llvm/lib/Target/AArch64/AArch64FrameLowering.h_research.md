# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64FrameLowering.h

Source group: `group-006401-ff919dd23bff`
Grouped report: `Docs/researches/groups/group-006401-ff919dd23bff_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64FrameLowering.h`

- Purpose: Declares the AArch64-specific `TargetFrameLowering` interface and exposes the backend’s frame-layout, unwind, spill, stack-probing, and SVE-stack APIs used by prologue/epilogue emission and PEI.
- Important symbols/config:
  - `SVEStackSizes` is the visible size carrier for split scalable vector/predicate regions.
  - Public overrides cover the full PEI lifecycle: pseudo call-frame elimination, prologue/epilogue emission, callee-save discovery/slot assignment, frame-index reference queries, shrink-wrapping support, pre-finalization hooks, and remark emission.
  - Public AArch64-specific queries include `canUseRedZone`, `needsWinCFI`, `requiresSaveVG`, `isFPReserved`, `getSEHFrameIndexOffset`, `getWinEHFuncletFrameSize`, and SVE size getters.
  - `isSupportedStackID` and `isStackIdSafeForLocalArea` make scalable vector and scalable predicate stacks first-class but exclude them from the preallocated local area.
  - Private helpers show the main internal structure: homogeneous prolog/epilog selection, hazard-slot determination, inline stack probing, SEH emission, scratch-register selection, and fixed-object sizing.
- Dependencies/integration:
  - Inherits from `TargetFrameLowering` and plugs into LLVM codegen hooks.
  - Couples directly to `AArch64FunctionInfo`, `AArch64InstrInfo`, and dedicated emitter classes through forward declarations and `friend` access.
  - The declaration surface makes clear that Windows unwind, SVE scalable objects, pointer authentication, MTE tagging remarks, and shrink-wrapping are all first-class responsibilities of this component.
- Risks:
  - API surface is broad and semantically dense; callers must respect distinctions between ordinary FI resolution, SP-preferred resolution, non-local/SEH resolution, and scalable-stack sizing.
  - Several helpers are intentionally target-policy heavy rather than generic; refactors that move behavior across `.cpp` helpers must preserve friend/private boundaries and PEI callback sequencing.
- Study notes:
  - Use this header as a map of the `.cpp`: public overrides roughly match LLVM frame-lowering phases, while private methods identify the specialized policy centers.
  - The comments on `hasSVECalleeSavesAboveFrameRecord` are especially useful for understanding why Windows changes spill order and FP placement.
