# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMBaseRegisterInfo.cpp

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBaseRegisterInfo.cpp`
- Purpose: base implementation of ARM `TargetRegisterInfo`, covering callee-saved policy, reserved registers, register allocation hints, frame/base pointer decisions, frame-index elimination, and some coalescing heuristics.
- Important symbols: `getCalleeSavedRegs()` selects save lists from calling convention, interrupt attributes, Swift attrs, Darwin/Windows split-push variants, and subtarget features. `getReservedRegs()` reserves SP/PC/FPSCR/APSR, frame/base pointer, optional `R9`, missing `D16-D31`, and `ZR`. Frame logic is concentrated in `hasBasePointer`, `canRealignStack`, `needsFrameBaseReg`, `isFrameOffsetLegal`, `materializeFrameBaseRegister`, `resolveFrameIndex`, and `eliminateFrameIndex`.
- Dependencies/config: depends on `ARMSubtarget`, `ARMFrameLowering`, `ARMFunctionInfo`, generated CSR tables from `ARMGenRegisterInfo.inc`, and address-mode decoders in `ARMAddressingModes`. Uses `ARMBaseInstrInfo` helpers like `rewriteARMFrameIndex`, `rewriteT2FrameIndex`, `emitARMRegPlusImmediate`, and `emitT2RegPlusImmediate`.
- Integration role: this code determines how PEI, scavenging, register allocation, stack access rewriting, and constant-pool materialization operate for ARM/Thumb variants. It is the bridge between abstract frame indices and concrete ARM addressing modes.
- Risks/study notes: many heuristics are conservative and architecture-mode-specific, especially for Thumb1/Thumb2 stack access and emergency spill reachability. `needsFrameBaseReg()` explicitly uses rough estimates (`Offset += 128`) and comments label some logic as SWAG, so this area is worth studying for spill/regression sensitivity. Frame-index elimination also assumes non-Thumb1 here and relies on exact opcode/address-mode encoding rules.
