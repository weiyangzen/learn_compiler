# Research: sources/llvm-project/llvm/lib/CodeGen/MacroFusion.cpp

Source group: `group-006296-3e8ab4afba32`
Grouped report: `Docs/researches/groups/group-006296-3e8ab4afba32_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MacroFusion.cpp`
Purpose: implements a machine-scheduler DAG mutation that clusters two instructions so the scheduler keeps them adjacent for target macro-fusion opportunities.

Important symbols/configuration:
`EnableMacroFusion` is the hidden `cl::opt<bool>` gate (`-misched-fusion`, default true). `NumFused` and `NumFusionConflicts` are statistics. Helpers `isHazard`, `getPredClusterSU`, `hasLessThanNumFused`, and `fuseInstructionPair` encode clustering policy. `MacroFusion` stores a list of target-provided `MacroFusionPredTy` predicates and a `FuseBlock` mode; `createMacroFusionDAGMutation` constructs the mutation and disables full-block scanning when `BranchOnly` is requested.

Dependencies:
Built on scheduler data structures `ScheduleDAGInstrs`, `SUnit`, `SDep`, and `ScheduleDAGMutation`, plus target callbacks through `TargetInstrInfo` and `TargetSubtargetInfo`. Debug/statistics infrastructure comes from LLVM support libraries.

Integration role:
This is a post-processing scheduler mutation, not an instruction selector or legality pass. `apply()` scans either the whole scheduling region or just the `ExitSU`, asking target predicates whether an anchor instruction can fuse and whether one of its predecessors forms a valid pair. On success, `fuseInstructionPair` adds a `Cluster` edge, assigns cluster indices, zeros latency on the pair edge, and adds artificial edges to keep unrelated dependencies from being scheduled between the fused instructions.

Risks:
The implementation currently supports only pairs; the `assert(hasLessThanNumFused(..., 2))` and TODOs document that longer chains need more dependency surgery. Fusion can be blocked by pre-existing clustering (`isClustered`), producing conflicts rather than partial merges. Because it rewrites scheduling constraints with artificial edges and latency tweaks, incorrect target predicates can overconstrain scheduling or create poor schedules even if correctness remains intact.

Study notes:
Read `scheduleAdjacentImpl()` first for selection logic, then `fuseInstructionPair()` for graph rewrites. The important invariant is that only strong/data predecessor edges are considered, while weak, anti, and output hazards are skipped. The mutation is target-policy-driven: this file provides generic scheduling mechanics, while targets decide which `(FirstMI, SecondMI)` pairs are worth fusing.
