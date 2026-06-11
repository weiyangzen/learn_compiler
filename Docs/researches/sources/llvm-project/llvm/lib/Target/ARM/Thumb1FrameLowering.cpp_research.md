# Research: sources/llvm-project/llvm/lib/Target/ARM/Thumb1FrameLowering.cpp

Source group: `group-006490-d8620afac10b`
Grouped report: `Docs/researches/groups/group-006490-d8620afac10b_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/Thumb1FrameLowering.cpp`
Purpose: Thumb1-specific frame lowering implementation for prologue/epilogue emission, call-frame elimination, and callee-saved spill/restore strategy.

Important symbols/configuration:
- Entry points: `emitPrologue`, `emitEpilogue`, `eliminateCallFramePseudoInstr`, `spillCalleeSavedRegisters`, `restoreCalleeSavedRegisters`.
- Stack adjustment helpers: `emitPrologueEpilogueSPUpdate`, `emitCallSPUpdate`.
- Thumb1-specific LR restore path: `needPopSpecialFixUp`, `emitPopSpecialFixUp`.
- Register-order utilities and split push/pop helpers for low vs high GPRs.

Dependencies:
- Uses `ARMFrameLowering`, `Thumb1InstrInfo`, `ThumbRegisterInfo`, `ARMFunctionInfo`, CFI builders, live-reg analysis, and ARM register classes.
- Depends on Thumb1 encoding constraints: low-register-only push/pop forms, no direct high-register memory ops, limited SP immediates, special LR handling.

Integration role:
- Converts abstract stack-frame decisions into legal Thumb1 machine sequences.
- Handles frame records, split push/pop of high registers via temporary low registers, stack realignment, base-pointer setup, and unwind CFI.
- Cooperates closely with `ThumbRegisterInfo` and `Thumb1InstrInfo` for large stack adjustments and legal temporary sequences.

Risks:
- The file is dense with ABI- and encoding-sensitive control flow; bugs here affect unwind info, return sequences, varargs, CMSE/v5T behavior, and correctness of saved LR/FP state.
- Thumb1 limitations force multi-step restore logic; temporary-register selection and live-in LR restoration are especially subtle.
- Many paths depend on `MachineInstr::FrameSetup/FrameDestroy` markers being intact.

Study notes:
- Read around the split between low-register and high-register save areas first; that explains much of the prologue/epilogue complexity.
- The “special pop fixup” exists because Thumb1 cannot generally pop directly into `LR` while also doing required SP adjustment.
