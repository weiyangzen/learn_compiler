# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64FrameLowering.cpp

Source group: `group-006401-ff919dd23bff`
Grouped report: `Docs/researches/groups/group-006401-ff919dd23bff_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64FrameLowering.cpp`

- Purpose: AArch64 backend implementation of `TargetFrameLowering`, responsible for frame layout policy, prologue/epilogue emission, callee-save spill/restore sequencing, frame-index resolution, stack probing, unwind/CFI emission, SVE/SME stack handling, Windows SEH integration, red-zone use, and stack-tagging optimization.
- Important symbols/config:
  - CLI toggles materially affecting behavior: `aarch64-redzone`, `stack-tagging-merge-settag`, `aarch64-order-frame-objects`, `aarch64-split-sve-objects`, `homogeneous-prolog-epilog`, `aarch64-stack-hazard-remark-size`, `aarch64-stack-hazard-in-non-streaming`, `aarch64-disable-multivector-spill-fill`.
  - SVE/SME sizing and placement are centralized in `determineSVEStackSizes`, `getZPRStackSize`, `getPPRStackSize`, `requiresSaveVG`, `determineStackHazardSlot`, and `orderFrameObjects`.
  - Frame base/offset selection is concentrated in `resolveFrameOffsetReference`, `getFrameIndexReference*`, `getFPOffset`, and `getStackOffset`; these encode the core FP/BP/SP decision tree.
  - Prologue/epilogue behavior is split between this file and helper emitters via `emitPrologue`/`emitEpilogue`, while this file still owns preparatory analyses and special cases such as `emitPacRetPlusLeafHardening`, `inlineStackProbe*`, and stack-tagging merge logic.
  - Callee-save packing is modeled by local `RegPairInfo` plus `computeCalleeSaveRegisterPairs`; pairing rules differ for Mach-O compact unwind, WinCFI, frame-record requirements, split SVE objects, and hazard padding.
- Dependencies/integration:
  - Depends heavily on `AArch64FunctionInfo`, `AArch64Subtarget`, `AArch64InstrInfo`, `AArch64RegisterInfo`, `MachineFrameInfo`, `CFIInstBuilder`, `WinEHFuncInfo`, and target opcode/register definitions.
  - Integrates with PEI/shrink-wrapping through overrides such as `determineCalleeSaves`, `assignCalleeSavedSpillSlots`, `processFunctionBeforeFrameFinalized`, and `processFunctionBeforeFrameIndicesReplaced`.
  - Windows unwind support is explicit: `needsWinCFI`, `insertSEH`, Win64 fixed-object sizing, funclet handling, and `getSEHFrameIndexOffset`.
  - Memory tagging optimization is handled late, before FI elimination, by `tryMergeAdjacentSTG` and `TagStoreEdit`, which rewrites adjacent MTE stack-tag stores into shorter unrolled or loop forms.
- Risks:
  - High policy density: FP/BP/SP selection, SVE scalable offsets, Win64 layout, compact unwind, and SME hazard padding interact in many branches; regressions are likely when adding new stack object kinds or unwind modes.
  - Several comments call out unsupported or conservative cases: scalable alignments `>16`, incomplete hazard coverage around VLAs/arguments/mixed-access objects, SEH offset logic for scalable vectors, and homogeneous prologue/epilogue exclusions.
  - Multiple transformations rely on exact ordering/invariants, e.g. CSI order, adjacent frame indices for pairs, contiguous SVE callee-save slots, and dead defs for tag-store merging.
- Study notes:
  - Read the top-of-file frame-layout commentary first; the later offset code mirrors those diagrams closely.
  - Good entry path: `determineCalleeSaves` -> `assignCalleeSavedSpillSlots` -> `determineSVEStackSizes` -> `resolveFrameOffsetReference` -> `spillCalleeSavedRegisters`/`restoreCalleeSavedRegisters`.
  - For platform-specific behavior, isolate Darwin/Mach-O compact unwind, Windows SEH/funclets, and SME/SVE paths separately; the file is easier to follow by those feature slices than top-to-bottom.
