# Research: sources/llvm-project/llvm/lib/CodeGen/CFGuardLongjmp.cpp

Source group: `group-006275-c6397ca7a4e1`
Grouped report: `Docs/researches/groups/group-006275-c6397ca7a4e1_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/CFGuardLongjmp.cpp`
- Purpose: inserts post-instruction symbols after `_setjmp`-like calls and records them as valid longjmp targets for Control Flow Guard metadata emission.
- Important symbols/configuration: gated by module `ControlFlowGuardMode` and `callsFunctionThatReturnsTwice()`; `runOnMachineFunction` collects call instructions whose global callee has `ReturnsTwice`, then assigns `$cfgsj_<func><n>` via `setPostInstrSymbol` and `addLongjmpTarget`.
- Dependencies/integration: uses `MachineFunction`, `MachineInstr`, `MachineOperand`, module attributes, and `MCSymbol` creation from the machine context. This is a narrowly scoped machine pass feeding later object emission.
- Risks/study notes: detection only handles calls discoverable through global operands; indirect calls or other target-specific encodings are not covered by this implementation.
