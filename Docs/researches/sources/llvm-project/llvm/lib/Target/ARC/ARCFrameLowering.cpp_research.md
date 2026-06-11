# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCFrameLowering.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCFrameLowering.cpp`
Implements ARC prologue/epilogue, callee-save layout, and call-frame pseudo elimination. Core helpers are `generateStackAdjustment`, `determineLastCalleeSave`, `emitRegUpdate`, and the main overrides on `ARCFrameLowering`.

Important behavior:
- Always marks `BLINK` as saved in `determineCalleeSaves`.
- Optional `arc-save-restore-funclet` uses external helpers like `__st_r13_to_r25` / `__ld_r13_to_r25` when enough callee-saved GPRs are live.
- Varargs reserve a fixed area early in the prologue using `ARCFunctionInfo::getVarArgsFrameIndex`.
- `MaxCallStackReq` is accumulated from `ADJCALLSTACKDOWN` when frame-pointer omission is enabled, then folded into final stack size.

Dependencies and integration:
- Relies on `ARCSubtarget`/`ARCInstrInfo` opcodes, `ARCMachineFunctionInfo`, `MachineFrameInfo`, CFI emission, and register scavenging.
- Pairs tightly with `ARCRegisterInfo::eliminateFrameIndex`, which assumes the frame pointer / stack pointer conventions established here.
- Uses fixed spill-slot assignment to keep FP/BLINK/r13-r25 at predictable offsets.

Risks / study notes:
- Several paths assume 4-byte stack alignment and word-sized spills.
- Save/restore funclets only support contiguous `r13..r25` ranges; behavior depends on `determineLastCalleeSave`.
- `spillCalleeSavedRegisters`/`restoreCalleeSavedRegisters` intentionally do nothing when funclets are used; prologue/epilogue own that work.
