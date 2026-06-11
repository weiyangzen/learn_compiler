# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterInfo.cpp

Source group: `group-006408-da286d7e5fb3`
Grouped report: `Docs/researches/groups/group-006408-da286d7e5fb3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64RegisterInfo.cpp`

- **Purpose:** Concrete `TargetRegisterInfo` implementation for AArch64 machine codegen. It centralizes callee-saved policy, preserved masks, reserved-register policy, frame/base-pointer behavior, frame-index elimination, register-allocation hints, and a few debug/unwind hooks.
- **Important symbols:** `getCalleeSavedRegs`, `getCallPreservedMask`, `getReservedRegs`, `hasBasePointer`, `eliminateFrameIndex`, `getRegAllocationHints`, `shouldCoalesce`, and `regNeedsCFI` are the main policy entry points. `createScratchRegisterForInstruction` and `getOffsetOpcodes` handle tricky frame/tag/debug cases.
- **Dependencies/configuration:** Heavily depends on generated data from `AArch64GenCallingConv.inc` and `AArch64GenRegisterInfo.inc`, plus `AArch64FrameLowering`, `AArch64InstrInfo`, `AArch64FunctionInfo`, `AArch64Subtarget`, and SME/SVE-specific helpers. Behavior is gated by calling convention, target OS, subtarget features, and function attributes like `SwiftError`, `ShadowCallStack`, `SpeculativeLoadHardening`, and SME/SVE flags.
- **Integration role:** This is the backend policy hub that the register allocator, frame lowering, scavenger, unwinder/debug emission, and call lowering all consult. The `.td` register model feeds it; this file turns that static register description into per-function decisions.
- **Risks/quirks:** Much logic assumes generated register ordering and subregister numbering remain stable, especially around `_HI`, `zsub*`, and tuple handling. Reserved-register policy is platform-sensitive and easy to regress for Darwin/Windows/Arm64EC/LFI/SME. One visible code smell is `isArgumentRegister()`’s `CallingConv::Win64` vararg branch, which calls `HasReg(...)` without returning its result.
- **Study notes:** The most valuable reading path is `getCalleeSavedRegs`/`getCallPreservedMask` first, then reserved-register logic, then frame-index elimination. The register-allocation-hint code is unusually important for SVE/SME tuple quality and for avoiding extra `movprfx`/copy traffic.
