# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRRegisterInfo.h

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRRegisterInfo.h`
- Purpose: declaration for AVR register-info policies.
- Important symbols: exposes the main overrides plus `splitReg` helper for decomposing 16-bit `DREGS` into lo/hi 8-bit registers.
- Integration role: shared by instruction info, lowering, and allocator/frame code; provides the target register policy surface used throughout this backend slice.
- Dependencies: generated `AVRGenRegisterInfo.inc`.
- Study notes: use this as an index for where to look in the `.cpp`; the backend-specific behavior is almost entirely implementation-side.
