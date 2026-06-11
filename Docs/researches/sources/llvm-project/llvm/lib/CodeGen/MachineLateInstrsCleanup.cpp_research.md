# Research: sources/llvm-project/llvm/lib/CodeGen/MachineLateInstrsCleanup.cpp

Source group: `group-006291-0e17ddb93ea9`
Grouped report: `Docs/researches/groups/group-006291-0e17ddb93ea9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineLateInstrsCleanup.cpp`
- Purpose: late pass that removes redundant simple instructions defining the same physical register with identical semantics, mainly immediate loads and frame-address anchor computations after frame-index elimination.
- Important symbols/configuration: `MachineLateInstrsCleanup`; `Reg2MIMap` and `RegKills`; `isCandidate`; `processBlock`; `removeRedundantDef`; `clearKillsForDef`; `NumRemoved` statistic.
- Dependencies: depends on `MachineInstr::isIdenticalTo`, `isSafeToMove`, register modification queries, CFG traversal in reverse post-order, and target frame register info from `TargetRegisterInfo`.
- Integration role: a local cleanup pass after register allocation (`NoVRegs` required) that opportunistically reuses already-available physical register values across predecessor-equivalent blocks and within a block.
- Risks: only handles narrow instruction shapes; correctness depends on conservative candidate filtering and kill-flag repair across predecessor chains; any hidden side effects or unmodeled operands would make reuse unsafe, so the pass intentionally rejects many instructions.
- Study notes: the important idea is not general CSE, but “same reg, same instruction, still live.” Track how predecessor agreement seeds reusable defs and how kill flags are cleared when the later redundant def is removed.
