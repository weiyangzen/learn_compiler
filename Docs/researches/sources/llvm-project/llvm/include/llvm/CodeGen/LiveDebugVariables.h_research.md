# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveDebugVariables.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveDebugVariables.h`
- Purpose: declares analysis/state for tracking source-level variable locations through register allocation, removing old `DBG_VALUE`s and re-emitting updated ones later.
- Important symbols: `LiveDebugVariables` with opaque `LDVImpl`, main APIs `analyze`, `splitRegister`, `emitDebugValues`, `releaseMemory`, plus legacy wrapper `LiveDebugVariablesWrapperLegacy`, new-PM `LiveDebugVariablesAnalysis`, and `LiveDebugVariablesPrinterPass`.
- Dependencies: `MachineFunction`, `LiveIntervals`, `VirtRegMap`, machine/new PM pass infrastructure.
- Integration role: bridges pre-RA virtual-register debug locations to post-RA physical or rewritten locations, coordinated with interval splitting and VRM renaming.
- Risks/invariants: correctness depends on being kept in sync with live interval updates, especially `splitRegister`. The analysis advertises `TracksDebugUserValues` as a machine-function property, so pass ordering/preservation matters.
- Study notes: conceptually, `analyze` ingests old debug state, `splitRegister` mirrors allocator changes, and `emitDebugValues` materializes final `DBG_VALUE`s.
