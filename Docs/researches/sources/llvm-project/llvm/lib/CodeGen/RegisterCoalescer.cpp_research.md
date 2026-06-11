# Research: sources/llvm-project/llvm/lib/CodeGen/RegisterCoalescer.cpp

Source group: `group-006301-3222184d5fe9`
Grouped report: `Docs/researches/groups/group-006301-3222184d5fe9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegisterCoalescer.cpp`
Purpose: core implementation of LLVM’s machine-level register coalescing pass. It removes/collapses copy-like instructions, merges `LiveInterval`s, repairs subregister liveness, and updates debug/PHI tracking after register rewrites. It serves both the legacy `MachineFunctionPass` (`RegisterCoalescerLegacy`) and the new PM entrypoint (`RegisterCoalescerPass::run`).

Important symbols/configuration:
- Global pass knobs via `cl::opt`: `EnableJoining`, `UseTerminalRule`, `EnableJoinSplits`, `EnableGlobalCopies`, `VerifyCoalescing`, plus compile-time throttles `LateRematUpdateThreshold`, `LargeIntervalSizeThreshold`, `LargeIntervalFreqThreshold`.
- `RegisterCoalescer` owns pass state: `MF/MRI/TRI/TII/LIS/SI/Loops`, worklists, deleted-instruction tracking, deferred interval updates, debug PHI maps, and class inflation candidates.
- `joinCopy()` is the main decision point: dead-copy elimination, undef-copy handling, reserved-physreg joining, interval joining, rematerialization fallback, commuting-copy elimination, partial redundancy removal, operand rewriting, shrink/cleanup, and hint updates.
- `JoinVals` encapsulates overlap/conflict analysis for value numbers during interval/subrange merge. Conflict modes (`CR_Keep`, `CR_Erase`, `CR_Merge`, `CR_Replace`, `CR_Unresolved`, `CR_Impossible`) are the key abstraction for understanding how overlapping defs are legalized.
- `joinVirtRegs()` and `joinReservedPhysReg()` implement the actual merge strategies for virtual-vs-virtual and virtual-to-reserved-physical cases.
- Debug-sensitive machinery: `buildVRegToDbgValueMap`, `checkMergingChangesDbgValues*`, and PHI tracking via `PHIValToPos` / `RegToPHIIdx`.

Dependencies:
- Heavy dependence on `LiveIntervals`, `LiveRange`, `SlotIndexes`, `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, and `RegisterClassInfo`.
- Uses target hooks for legality/profitability: `TRI->shouldCoalesce`, register-class composition helpers, physreg/subreg mapping, and `TII` commuting/rematerialization support.
- Preserves/relies on loop depth and CFG analyses for block ordering and local-vs-global coalescing heuristics.

Integration role:
- Runs after SSA-based machine IR liveness is available and before/around register allocation stages that benefit from fewer copies and adjusted register classes.
- Mutates machine instructions, live intervals, subranges, debug locations, regalloc hints, and sometimes register classes (`recomputeRegClass`, inflation pass at end).
- Handles both local coalescing and global copy optimization, with special treatment for split-edge blocks and terminal-rule deprioritization.

Risks:
- Correctness is tightly coupled to `LiveIntervals`/`SlotIndexes`; stale maps or missed shrink/extend steps would create invalid liveness.
- Subregister handling is complex: partial copies, dead/undef lane pruning, `read-undef` flag repair, and main-range/subrange synchronization are common bug surfaces.
- Debug-info preservation is best-effort and explicitly marks some `DBG_VALUE`s undef when value identity cannot be proven.
- Compile-time control relies on heuristics (`LargeLIVisitCounter`, deferred updates, terminal rule); aggressive changes can regress compile time badly.

Study notes:
- Read in this order: `CoalescerPair::setRegisters` -> `joinCopy` -> `joinIntervals` -> `joinVirtRegs` -> `JoinVals::{mapValues,resolveConflicts,pruneValues,eraseInstrs}`.
- The file’s long mid-file comment documents the conflict taxonomy; it is the conceptual center of the implementation.
- A useful mental model: the pass is less “merge two intervals” and more “prove all overlapping defs can be rewritten, erased, or lane-pruned without breaking liveness/debug semantics”.
