# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYFrameLowering.cpp

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYFrameLowering.cpp`
- Purpose: owns stack-frame layout and prologue/epilogue generation for CSKY, including FP/BP decisions, stack realignment, callee-save spills, call-frame pseudos, and frame-index base selection.
- Important symbols: `determineFrameLayout`, `emitPrologue`, `emitEpilogue`, `determineCalleeSaves`, `adjustReg`, and `getFrameIndexReference`; `R8` is the frame pointer, `R7` the dedicated base pointer for var-sized objects, and `R14` the stack pointer.
- Integration, risks, study notes: depends on `CSKYMachineFunctionInfo` bookkeeping, `CSKYInstrInfo` immediate-materialization helpers, `MachineFrameInfo`, and `RegScavenger`; notable behaviors are forced LR spilling for large functions to enable far-branch repair, interrupt handlers saving broad caller-saved/FP sets, and multiple FIXME-level assumptions that each callee-save spill/restore is one instruction.
