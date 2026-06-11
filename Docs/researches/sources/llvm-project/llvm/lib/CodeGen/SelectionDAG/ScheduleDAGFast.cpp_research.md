# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGFast.cpp

Source group: `group-006308-d1528c9fb372`
Grouped report: `Docs/researches/groups/group-006308-d1528c9fb372_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/ScheduleDAGFast.cpp`
- Purpose: implements a minimal bottom-up pre-RA scheduler and a “linearize only” alternative. The fast scheduler prioritizes compile speed over scheduling quality.
- Important symbols/configuration: `FastPriorityQueue`, `ScheduleDAGFast`, stats `NumUnfolds/NumDups/NumPRCopies`, live-physical-register tracking arrays, and the bottom-up loop `ListScheduleBottomUp`. Also defines `ScheduleDAGLinearize`.
- Dependencies: built on `ScheduleDAGSDNodes`, `InstrEmitter`, `TargetInstrInfo`, `TargetRegisterInfo`, inline asm parsing, and `SUnit` graph machinery.
- Integration role: registered as schedulers `"fast"` and `"linearize"`. `ScheduleDAGFast` resolves live physreg conflicts by delaying, backtracking through duplication/unfolding, or inserting copies. `ScheduleDAGLinearize` simply topologically emits the DAG and is explicitly unsafe for physreg-heavy targets.
- Risks: heuristics are intentionally weak; bottom-up physreg handling only addresses a narrow class of conflicts and assumes single interfering reg in some repair paths. Linearization ignores true scheduling concerns and warns about physreg dependency issues.
- Study notes: compare `CopyAndMoveSuccessors` here against the richer RRList version; this file uses similar repair techniques with far less bookkeeping. `forceUnitLatencies()` returning true explains why height/depth precision is coarse.
