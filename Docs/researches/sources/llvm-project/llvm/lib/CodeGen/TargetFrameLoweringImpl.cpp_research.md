# Research: sources/llvm-project/llvm/lib/CodeGen/TargetFrameLoweringImpl.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TargetFrameLoweringImpl.cpp`
Purpose: default implementation of target frame-lowering hooks for stack/frame index addressing, callee-save decisions, CFA support, and CSR spill/restore helpers.

Important symbols/configuration:
- Addressing helpers:
  - `getFrameIndexReference()` returns frame-reg-relative offset using `MachineFrameInfo` stack size, local area offset, and offset adjustment.
  - `getFrameIndexReferenceFromSP()` returns an analysis-friendly entry-SP-relative offset.
- Callee-save logic:
  - `getCalleeSaves()`, `determineCalleeSaves()`, `enableCalleeSaveSkip()`.
  - Considers IPRA, naked functions, noreturn+nounwind skip, `callsUnwindInit()`, and physreg modification.
- Other hooks: `enableCFIFixup()`, `needsFrameIndexResolution()`, `allocateScavengingFrameIndexesNearIncomingSP()`, `isSafeForNoCSROpt()`.
- Default CFA accessors `getInitialCFAOffset/Register()` are unimplemented and `llvm_unreachable`.

Dependencies:
- `MachineFrameInfo`, `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, `TargetMachine`, `MCAsmInfo`, function attributes.

Integration role:
- Base implementation used by targets unless overridden.
- Directly supports stack analysis passes like stack-frame-layout reporting via SP-relative offsets.

Risks:
- Several methods are intentionally conservative defaults; targets with unusual frame layouts must override them.
- `getInitialCFAOffset/Register()` are hard traps if called without target implementation.
- CSR optimization safety relies on function attributes and tail-call user scanning, not deeper whole-program proof.

Study notes:
- This file is the baseline contract between generic codegen and target frame-lowering implementations.
- The distinction between “real codegen reference” and “analysis SP-relative reference” is important and visible here.
