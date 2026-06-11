# Research: sources/llvm-project/llvm/lib/CodeGen/PHIEliminationUtils.cpp

Source group: `group-006297-f6d05d29e448`
Grouped report: `Docs/researches/groups/group-006297-f6d05d29e448_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PHIEliminationUtils.cpp`
Purpose: helper logic for choosing a safe insertion point for PHI source copies in predecessor blocks.

Important symbols/configuration: `hasInlineAsmBrToSuccessor` detects `INLINEASM_BR` cases that require special handling; `findPHICopyInsertPoint` places copies after local defs of `SrcReg` but before calls to EH pads or `INLINEASM_BR`, then normalizes past PHIs/labels and before debug nodes.

Dependencies: uses `MachineBasicBlock`, `MachineInstr`, `MachineRegisterInfo`, and `TargetOpcode`.

Integration role: used by PHI elimination to avoid inserting copies after control-transfer points that may bypass the intended successor edge.

Risks: comments explicitly assume at most one call-with-EHPad-successor or `INLINEASM_BR` per block. Placement is edge-sensitive and must respect both defs and exceptional/indirect control flow.

Study notes: this file encodes the backend’s practical notion of “edge execution point” for copies. It is small but important for exceptional CFG correctness.
