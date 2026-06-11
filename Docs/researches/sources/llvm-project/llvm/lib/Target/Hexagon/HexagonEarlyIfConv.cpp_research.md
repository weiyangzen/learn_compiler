# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonEarlyIfConv.cpp

Source group: `group-006506-b1ce72f26b6f`
Grouped report: `Docs/researches/groups/group-006506-b1ce72f26b6f_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonEarlyIfConv.cpp`

- Purpose: Hexagon-specific early if-conversion on machine SSA. It only predicates stores and unconditional jumps; other instructions from the side block are speculated if they are safe.
- Important configuration:
  - `EnableHexagonBP`: enables branch-probability gating.
  - `SizeLimit`: caps total converted instruction cost.
  - `SkipExitBranches`: rejects loop-exiting branches.
- Core symbols:
  - `FlowPattern` models `SplitB`, `TrueB`, `FalseB`, `JoinB`, and predicate register.
  - `matchFlowPattern` recognizes simple diamonds/triangles by inspecting `J2_jumpt`/`J2_jumpf` plus optional `J2_jump`.
  - `isValidCandidate`, `isValid`, `isProfitable` enforce legality and cost.
  - `predicateInstr`, `predicateBlockNB`, `buildMux`, `updatePhiNodes`, `convert`, `simplifyFlowGraph` implement the rewrite.
- Dependencies: `HexagonInstrInfo`, `HexagonSubtarget`, `MachineDominatorTree`, `MachineLoopInfo`, `MachineBranchProbabilityInfo`, `MachineRegisterInfo`. The pass preserves dominator info explicitly while mutating CFG.
- Integration role:
  - Converts CFG-local control flow into predicated stores plus mux/select operations such as `C2_mux`, `PS_pselect`, `PS_vselect`, `PS_wselect`.
  - Feeds later Hexagon legalization/cleanup passes; notably it introduces mux-like instructions that `HexagonExpandCondsets` is designed to break down later.
- Risks:
  - The file contains explicit `KLUDGE` comments around `EH_LABEL` and branch analysis limitations.
  - Predicate-register PHIs are rejected; PHIs with `IMPLICIT_DEF` inputs are also rejected to avoid manufacturing real uses of undef.
  - Profitability is heuristic: packet “spare room,” PHI-to-MUX cost, branch-probability thresholds, and predicate-definition count all gate conversion.
  - `buildMux` only supports specific register classes; unexpected classes abort.
- Study notes: this pass is CFG-structural, not purely local. Read it in three stages: pattern recognition, legality/profitability screens, then rewrite plus CFG cleanup.
