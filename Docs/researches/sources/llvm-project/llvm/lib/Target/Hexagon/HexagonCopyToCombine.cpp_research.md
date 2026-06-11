# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCopyToCombine.cpp

Source group: `group-006503-71c03ed920b3`
Grouped report: `Docs/researches/groups/group-006503-71c03ed920b3_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonCopyToCombine.cpp`
Purpose: merges adjacent or movable 32-bit transfer/immediate-transfer instructions into wider Hexagon combine operations, and sometimes into `CONST64`, to reduce code size and exploit double-register forms.

Important symbols/configuration:
- Hidden flags:
  - `disable-merge-into-combines`
  - `disable-const64`
  - `max-num-inst-between-tfr-and-nv-store`
- `MachineFunctionProperties().setNoVRegs()`: pass requires physical-register code.
- Candidate classification:
  - `isCombinableInstType` recognizes `A2_tfr`, `A2_tfrsi`, and `V6_vassign`.
  - `areCombinableOperations` checks encoding feasibility, including mixed immediate/register combinations and `CONST64` legality.
- Motion/safety:
  - `findPotentialNewifiableTFRs` protects transfers feeding potentially newifiable stores.
  - `isSafeToMoveTogether` performs hazard checks, kill-flag adjustments, debug-instruction handling, and chooses insertion side.
- Emission helpers: `emitCombineRR/RI/IR/II`, `emitConst64`.

Dependencies/integration:
- Uses `HexagonInstrInfo`, `HexagonSubtarget`, `TargetRegisterInfo`, physical subregister/superregister relations, and Hexagon opcode families (`A2_combinew`, `A4_combine*`, `CONST64`, `V6_vcombine`).
- Sensitive to subtarget features such as HVX (`useHVXOps`) and tiny-core resource constraints (`CONST64` disabled there unless size opts force it).

Integration role:
- Runs as a machine peephole/packing pass after virtual registers are gone.
- Transforms pairs of neighboring 32-bit defs into 64-bit or wider vector defs when destination registers are adjacent and even-aligned.
- Also preserves store-newification opportunities by avoiding combines that would turn a newifiable single-word transfer into a double-register def.

Risks:
- Safety logic is intentionally conservative around side effects, kills, aliases, and debug instructions; missed combines are likely by design.
- The global flag `IsConst64Disabled` is mutated inside `runOnMachineFunction`; as a command-line option object, that statefulness can affect later functions in the same process.
- Pair search stops once it sees an unsafe candidate or redefinition of `I1`’s dest, so later valid pairings in the block are ignored.

Study notes:
- The crucial constraint is not just opcode compatibility but physical-register adjacency and whether one instruction can be legally moved next to the other.
- Read the pass in this order: `findPotentialNewifiableTFRs` → `findPairable` → `isSafeToMoveTogether` → `combine` → emission helpers.
- Immediate-combine encoding asymmetry matters: high and low halves have different immediate-width affordances.
