# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PrologueEpilogue.cpp

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PrologueEpilogue.cpp`
- Purpose: Emits and finalizes AArch64 machine-level prologue/epilogue code, including stack allocation, callee-save layout, SVE/SME handling, CFI, Win64 SEH, pointer-auth pseudos, shadow call stack, Swift async FP tagging, red zone, and stack probing.
- Important symbols: `AArch64PrologueEpilogueCommon`, `AArch64PrologueEmitter`, `AArch64EpilogueEmitter`; helpers such as `convertCalleeSaveRestoreToSPPrePostIncDec`, `fixupCalleeSaveRestoreStackOffset`, `allocateStackSpace`, `emitFramePointerSetup`, `emitWindowsStackProbe`, `emitShadowCallStackPrologue/Epilogue`, `emitSwiftAsyncContextFramePointer`, `partitionSVECS`, `getSVEStackFrameSizes`, `getSVEStackAllocations`.
- Dependencies: Tight coupling with `AArch64FrameLowering`, `AArch64FunctionInfo`, `AArch64Subtarget`, `AArch64InstrInfo`, `MachineFrameInfo`, `CFIInstBuilder`, DWARF, SEH pseudos, `emitFrameOffset`, and target-lowering/libcall hooks.
- Integration role: This is the core frame-lowering implementation for AArch64 MI. It decides stack layout strategy, rewrites save/restore instructions into pre/post-index forms, inserts pseudo markers for later pointer-auth expansion, and maintains unwind metadata consistency across DWARF and Windows.
- Risks: Dense control flow with many interacting modes: SVE split vs above-frame-record layout, realignment, var-sized objects, funclets, homogeneous prolog/epilog, Windows probing/unwind limits, red-zone exclusion, ShadowCallStack, MTE, Swift async, and pointer authentication. Small changes can break ABI, unwindability, or correctness.
- Study notes: Read in phases: common helpers, prologue emission, epilogue emission, then special features. The comments are unusually informative and explain many invariants.
