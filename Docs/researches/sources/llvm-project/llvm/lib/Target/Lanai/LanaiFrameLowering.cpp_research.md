# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiFrameLowering.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiFrameLowering.cpp`
- Purpose: Lanai frame layout, prologue/epilogue emission, dynamic-allocation pseudo replacement, and callee-save frame object reservation.
- Important symbols: `determineFrameLayout`, `replaceAdjDynAllocPseudo`, `emitPrologue`, `emitEpilogue`, `eliminateCallFramePseudoInstr`, `determineCalleeSaves`.
- Dependencies/integration: coordinates with `LanaiRegisterInfo`, `LanaiInstrInfo`, delay-slot filler, and fixed stack-slot conventions for saved `RCA`/`FP`.
- Risks/study notes: comments note possible over-allocation; epilogue correctness depends on delay-slot filler moving `RET` relative to restore instructions; `ADJDYNALLOC` lowering depends on precomputed max call frame size.
