# Research: sources/llvm-project/llvm/lib/CodeGen/CFIFixup.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CFIFixup.cpp`
- Purpose: repairs unwind-state discontinuities introduced by final block layout by inserting `.cfi_remember_state`/`.cfi_restore_state` or recreating prologue CFI state at block entries.
- Important symbols/configuration: `findPrologueEnd`, `computeBlockInfo`, `fixupBlock`, `insertRememberRestorePair`, and `cloneCfiPrologue`; `BlockFlags` tracks reachability plus frame-state properties (`StrongNoFrameOnEntry`, `HasFrameOnEntry/Exit`).
- Dependencies/integration: relies on `TargetFrameLowering` hooks `enableCFIFixup`, `enableFullCFIFixup`, and `resetCFIToInitialState`; uses section boundaries (`MBBSectionID`) and physical block order rather than pure CFG order for final unwind-table correctness.
- Risks/study notes: the file documents strict preconditions: prologue/epilogue structure, no CFI in loops, self-contained epilogues; known limitations include epilogues laid out before prologue and split SP/frame-pointer adjustments.
