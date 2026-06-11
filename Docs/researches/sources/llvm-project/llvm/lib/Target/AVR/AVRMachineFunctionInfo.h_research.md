# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRMachineFunctionInfo.h

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRMachineFunctionInfo.h`
- Purpose: AVR-specific per-`MachineFunction` state container.
- Important symbols: booleans for `HasSpills`, `HasAllocas`, `HasStackArgs`, interrupt/signal handler classification, `CalleeSavedFrameSize`, and `VarArgsFrameIndex`. Constructor derives ISR/signal status from calling convention or function attributes.
- Integration role: consulted by register info (`getCalleeSavedRegs`), lowering (`LowerVASTART`, varargs setup, returns), and likely frame lowering/prolog-epilog code outside this subset.
- Dependencies: `MachineFunctionInfo`, `Function`, `CallingConv`.
- Risks: several fields are pure backend bookkeeping and must be updated consistently by other passes; stale values could affect save-list choice or frame layout. `VarArgsFrameIndex` defaulting to `0` is harmless only if set before use.
- Study notes: short but important; it explains how interrupt handling influences register save policy and return opcode choice elsewhere.
