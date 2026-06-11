# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMOptimizeBarriersPass.cpp

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMOptimizeBarriersPass.cpp`
- Purpose: machine-function pass that removes redundant consecutive `DMB` barriers when only instructions that can move across a barrier appear between them.
- Important symbols/config:
  - Statistic: `NumDMBsRemoved`.
  - `CanMovePastDMB` rejects loads, stores, unmodeled side effects, calls, and returns.
  - `ARMOptimizeBarriersPass::runOnMachineFunction` tracks the last removable `DMB` and compares `DMBType` immediate operands so only identical barriers are coalesced.
- Dependencies:
  - Uses `ARM::DMB` opcode, `MachineFunctionPass`, and standard machine instruction side-effect predicates.
- Integration role:
  - Post-RA style machine pass (`NoVRegs` required) doing simple local redundancy cleanup within each basic block.
- Risks:
  - Analysis is purely intra-block and intentionally conservative; it does not reason about control flow or finer-grained memory effects.
  - Safety depends on `CanMovePastDMB` being conservative enough; currently it assumes any possible memory access or control transfer blocks removal.
- Study notes:
  - The pass removes only the later barrier, not by motion but by proving the earlier one already orders everything relevant.
  - File header/comment formatting is rough, but implementation is straightforward.
