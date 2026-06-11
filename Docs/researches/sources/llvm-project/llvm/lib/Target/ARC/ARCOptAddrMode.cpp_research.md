# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCOptAddrMode.cpp

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCOptAddrMode.cpp`
Implements a pre-regalloc machine pass that folds `LD/ST + ADD/SUB` into post-increment addressing forms. The pass depends on dominator information and ARC-specific opcode mapping metadata.

Important flow:
- `tryToCombine` only considers load/store with immediate offset `0` and virtual base registers.
- Candidate increment must be `ADD_rru6` or `SUB_rru6`, and the increment must also fit load/store S9 constraints.
- `canJoinInstructions`, `canFixPastUses`, and `fixPastUses` allow limited code motion and rewrite later users of the old base register.
- `changeToAddrMode` swaps the opcode to a generated post-increment form using `ARC::getPostIncOpcode`.

Dependencies:
- Uses `ARCInstrInfo` base/offset queries and generated instruction mapping info from `ARCInstrInfo.h`.
- Scheduled in `ARCTargetMachine::addPreRegAlloc()` after pseudo expansion.

Risks / study notes:
- Only post-increment is implemented; pre-increment is explicitly TODO.
- The transformation is conservative around stores, side effects, and non-immediate offsets, but it still rewrites later users, so dominator reasoning is critical.
- Debug/kill flags are handled lightly; this area is worth careful regression study.
