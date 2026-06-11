# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonNewValueJump.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonNewValueJump.cpp`
- Purpose: post-RA pass that fuses feeder + compare + predicated branch into Hexagon “new value jump” instructions.
- Important symbols/config: statistics `NumNVJGenerated`; knobs `nvj-count`, `disable-nvjump`; helpers `canBeFeederToNewValueJump`, `commonChecksToProhibitNewValueJump`, `canCompareBeNewValueJump`, `getNewValueJumpOpcode`, `isNewValueJumpCandidate`.
- Core logic: walks each MBB bottom-up, finds eligible jump, then defining compare for the predicate, then a movable feeder for one compare operand; validates hazards, kill/use interference, store/call/barrier exclusions, packetizer availability, and branch bias, then splices feeder/compare before jump and replaces them with a chosen `J4_*jumpnv_*` opcode.
- Dependencies: `MachineBranchProbabilityInfo`, Hexagon subtarget/register/instr info, post-RA physical-register reasoning, packetizer enable flag.
- Integration role: backend-specific branch peephole contingent on packetization and new-value hardware support.
- Risks: many ad hoc movement checks compensate for absent global physreg liveness; comments note this should ideally run earlier but cannot because of spills; pass unconditionally returns `true` after processing, even if no NVJ was formed.
- Study notes: the opcode-selection table in `getNewValueJumpOpcode` is the semantic core; confirm compare polarity, operand swapping, and branch-probability-based taken/non-taken variant selection.
