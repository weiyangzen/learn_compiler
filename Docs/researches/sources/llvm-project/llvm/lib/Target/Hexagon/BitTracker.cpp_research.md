# Research: sources/llvm-project/llvm/lib/Target/Hexagon/BitTracker.cpp

Source group: `group-006501-eb7b78b63dea`
Grouped report: `Docs/researches/groups/group-006501-eb7b78b63dea_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/BitTracker.cpp`
- Purpose: target-independent SSA bit-propagation engine implementation. It tracks each virtual-register bit as constant `0/1`, reference-to-another-bit, or top/bottom-equivalent lattice values, then propagates through CFG and uses.
- Important symbols/configuration: pretty-printers for `BitValue`/`RegisterCell`; `RegisterCell` operations (`meet`, `insert`, `extract`, `rol`, `fill`, `cat`, `cl`, `ct`, `regify`); `MachineEvaluator` helpers (`eIMM`, `eADD`, `eSUB`, shifts, logical ops, extend/extract/insert helpers); worklist engine methods (`visitPHI`, `visitNonBranch`, `visitBranchesFrom`, `runEdgeQueue`, `runUseQueue`, `run`).
- Dependencies: uses `MachineFunction`, `MachineInstr`, `MachineBasicBlock`, `MachineRegisterInfo`, and evaluator callbacks supplied by a target-specific subclass. The generic default evaluator only handles `REG_SEQUENCE` and `COPY`.
- Integration role: this is the reusable engine underneath Hexagon bit-level analyses/optimizations. It records executable CFG edges and executable instructions separately, processes PHIs with lattice meet, reevaluates dependent uses when cells change, and supports branch-sensitive propagation through target-provided branch evaluation.
- Risks: semantics are dense and correctness depends on the `MachineEvaluator` honoring ref/self conventions. `toInt` iterates bits in a way that appears opposite to the documented “bit 0 is LSB” convention, so consumers should verify expectations carefully. `fill(B,E,...)` behaves like a half-open range, unlike `BitMask`’s inclusive semantics; that mismatch is easy to misuse. Queue processing uses early `return` in some duplicate/revisited cases, which is subtle but intentional-looking.
- Study notes: read this together with `BitTracker.h`. The algorithm is easiest to follow by tracing one PHI update (`visitPHI`) and one non-PHI reevaluation (`visitNonBranch`) while watching how `RegisterCell::meet` bottoms bits to self-refs.
