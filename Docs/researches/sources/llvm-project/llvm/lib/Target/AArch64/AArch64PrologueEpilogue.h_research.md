# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PrologueEpilogue.h

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PrologueEpilogue.h`
- Purpose: Declares the prologue/epilogue emitter classes and shared SVE stack-layout abstractions used by the `.cpp`.
- Important symbols: `SVEFrameSizes`, `SVEStackAllocations`, `AArch64PrologueEpilogueCommon::SVEStackLayout`, `AArch64PrologueEmitter`, `AArch64EpilogueEmitter`, plus helper method declarations for stack allocation, FP setup, restores, and finalization.
- Dependencies: Includes `AArch64RegisterInfo.h`, `LivePhysRegs`, `MachineFunction`; forward-declares other AArch64 backend classes.
- Integration role: Encapsulates stateful emission logic so frame lowering can delegate prologue/epilogue construction without putting all state into `AArch64FrameLowering`.
- Risks: Comments note which flags are expected to mutate and which are constructor-set invariants; callers and maintainers need to respect that split.
- Study notes: Useful roadmap for the large implementation file. The destructor side effects are important: prologue destructor updates `MF.setHasWinCFI`, epilogue destructor calls `finalizeEpilogue()`.
