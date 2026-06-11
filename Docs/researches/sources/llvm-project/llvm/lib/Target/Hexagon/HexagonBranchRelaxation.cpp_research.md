# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBranchRelaxation.cpp

Source group: `group-006502-49c16b48b553`
Grouped report: `Docs/researches/groups/group-006502-49c16b48b553_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonBranchRelaxation.cpp`
- Purpose: post-isel `MachineFunctionPass` that marks long-distance Hexagon branches as constant-extended when estimated displacement exceeds branch range.
- Important symbols/config:
  - CLI knob `branch-relax-safety-buffer` adds heuristic slack because exact final layout is unknown.
  - `computeOffset` estimates per-block byte offsets, accounting for alignment and pessimistically assuming every extendable branch uses an extender.
  - `isJumpOutOfRange` analyzes branch targets and checks estimated distance with `HexagonInstrInfo::isJumpWithinBranchRange`.
- Dependencies:
  - Requires `HexagonInstrInfo`, `HexagonSubtarget`, `MachineBasicBlock`, `MachineInstr`, and `MachineFunctionPass`.
  - Uses `analyzeBranch`, `isNewValueJump`, `getCExtOpNum`, `isExtendable`, `isExtended`, and Hexagon target flags.
- Integration role:
  - It does not rewrite CFG or synthesize alternate control flow; it only tags the expandable operand with `HMOTF_ConstExtended`.
  - This is layout-sensitive cleanup before emission/MC lowering.
- Risks:
  - Offset estimation is heuristic, not exact; it can over-extend or still miss edge cases if code size assumptions drift.
  - Only MBB-target operands are understood for extension; unexpected branch forms assert.
  - The pass explicitly notes hardware-loop relaxation is not merged here yet.
- Study notes:
  - The key design choice is “soft relaxation”: mark operands as constant-extended instead of rebuilding branch instructions.
