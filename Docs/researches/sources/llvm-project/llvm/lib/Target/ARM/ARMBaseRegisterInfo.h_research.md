# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMBaseRegisterInfo.h

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMBaseRegisterInfo.h`
- Purpose: declaration surface for the ARM base register-info implementation shared by ARM variants.
- Important symbols: `ARMRI::{RegPairOdd, RegPairEven, RegLR}` define custom register-allocation hints; `ARMBaseRegisterInfo` carries `BasePtr = ARM::R6` and declares all major overrides for callee-saved masks, reserved regs, pointer/cross-copy classes, frame/base pointer handling, scavenging requirements, frame-index elimination, and coalescing.
- Dependencies/config: includes ARM base info, generic `TargetRegisterInfo`, `MachineInstr`, and calling-convention types. Generated register metadata comes from `ARMGenRegisterInfo.inc`.
- Integration role: provides the ABI-facing and frame-lowering-facing API contract implemented in the `.cpp`, and is included by instruction-info code and other ARM backend components.
- Risks/study notes: the header exposes several non-`override` target utilities (`getCalleeSavedRegsViaCopy`, `getTLSCallPreservedMask`, `getLocalAddressRegister`, `emitLoadConstPool`) that backend passes may depend on directly. `BasePtr` being fixed to `R6` is a notable backend convention to track.
