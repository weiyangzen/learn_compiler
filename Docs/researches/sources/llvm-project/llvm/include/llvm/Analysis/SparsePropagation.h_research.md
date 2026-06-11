# Research: sources/llvm-project/llvm/include/llvm/Analysis/SparsePropagation.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/SparsePropagation.h`
Purpose: generic sparse conditional propagation framework, analogous to SCCP but parameterized by arbitrary lattice key/value types and a client-defined transfer function. Important symbols: `LatticeKeyInfo` translation hooks, `AbstractLatticeFunction` virtual API (`ComputeLatticeVal`, `MergeValues`, `ComputeInstructionState`, `GetValueFromLatticeVal`, special-PHI handling), and `SparseSolver` state/worklists (`ValueState`, `BBExecutable`, `KnownFeasibleEdges`) with core methods `Solve`, `MarkBlockExecutable`, `visitPHINode`, `getFeasibleSuccessors`. Dependencies are LLVM IR CFG classes, `DenseMap`, `SmallVector`, and debug logging; clients must also provide `DenseMapInfo` if `LatticeKey` is nonstandard. Risks/study notes: solver behavior assumes monotone merges toward overdefined, treats large PHIs (>64 incomings) as immediately overdefined, and only understands branch/switch feasibility through constant materialization from lattice values.
