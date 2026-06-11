# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRRegisterInfo.cpp

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRRegisterInfo.cpp`
- Purpose: AVR `TargetRegisterInfo` implementation for callee-saved sets, reserved regs, frame-index elimination, frame register selection, pointer register policy, register splitting, and coalescing constraints.
- Important symbols: `getCalleeSavedRegs`, `getCallPreservedMask`, `getReservedRegs`, `eliminateFrameIndex`, `getFrameRegister`, `getPointerRegClass`, `splitReg`, `shouldCoalesce`.
- Frame handling details: `eliminateFrameIndex` rewrites `FRMIDX` pseudos into frame-pointer copies plus `ADIW`/`SUBIW`-style adjustments, folds adjacent offset instructions, and materializes large frame offsets by temporarily adjusting/restoring `Y` and preserving `SREG`. Normal frame-index operands are rewritten to `R29R28 + imm6`.
- Integration role: central for register allocation and PEI interaction. It enforces AVR architectural reservations (`R0`, `R1`, `SP`, always `Y`; more on tiny cores), constrains pointer-class usage, and mediates stack slot accesses emitted by `AVRInstrInfo`.
- Dependencies: `AVRMachineFunctionInfo`, `AVRSubtarget`, `AVRInstrInfo`, frame lowering, generated register tables.
- Risks: the large-offset frame-index rewrite is invasive and flag-sensitive; comments explicitly mention the need to save/restore `SREG` to avoid breaking compare+branch sequences. Always reserving `Y` is pragmatic but may cost registers. Tiny-core reservations drastically shrink allocatable state.
- Study notes: focus on `eliminateFrameIndex`; it explains many stack-frame constraints and why some pseudos exist in `AVRInstrInfo.td`.
