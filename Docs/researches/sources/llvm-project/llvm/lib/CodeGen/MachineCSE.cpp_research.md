# Research: sources/llvm-project/llvm/lib/CodeGen/MachineCSE.cpp

Source group: `group-006289-608d39e80ddc`
Grouped report: `Docs/researches/groups/group-006289-608d39e80ddc_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineCSE.cpp`
- Purpose: performs machine SSA common subexpression elimination, plus a simple PRE step that hoists equivalent computations to make later CSE possible.
- Important symbols/config: `MachineCSEImpl`, scoped value numbering table `VNT`, `PREMap`, `ScopeMap`, `PerformTrivialCopyPropagation`, `ProcessBlockCSE`, `PerformSimplePRE`; hidden knobs `csuses-threshold` and `aggressive-machine-cse`.
- Dependencies: requires machine SSA, `MachineDominatorTree`, `MachineBlockFrequencyInfo`, `MachineRegisterInfo`, `TargetInstrInfo`, `TargetRegisterInfo`; uses `ScopedHashTable`, dominance DFS, and target hooks such as `isAsCheapAsAMove()` and `getMachineCSELookAheadLimit()`.
- Integration role: walks dominator scopes, propagates trivial copies to expose CSEs, optionally commutes instructions to match expressions, handles limited physreg-sensitive CSE, then does register replacement and dead MI deletion; preserves CFG/MDT/MBFI/loop info.
- Risks: profitability is heuristic and pressure-aware only approximately; physreg reuse is intentionally conservative and mostly local/sole-predecessor; only invariant/dereferenceable loads are eligible; PRE may create dead instructions that are expected to be cleaned later; nonlocal convergent CSE/PRE is blocked conservatively.
- Study notes: the safety boundary is in `isCSECandidate`, `hasLivePhysRegDefUses`, and `PhysRegDefsReach`; the profitability boundary is `isProfitableToCSE` and `isProfitableToHoistInto`.
