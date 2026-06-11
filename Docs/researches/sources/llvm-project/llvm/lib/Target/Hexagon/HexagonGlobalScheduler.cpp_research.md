# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGlobalScheduler.cpp

Source group: `group-006508-d0279b7f6380`
Grouped report: `Docs/researches/groups/group-006508-d0279b7f6380_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGlobalScheduler.cpp`

Purpose: late Hexagon machine pass that repairs missed packetization/scheduling opportunities by pulling instructions upward across packets/basic blocks, then cleaning exposed CFG/branch patterns. It explicitly warns that it breaks liveness assumptions for later passes, so it is intended near the end of codegen.

Important symbols/configuration:
- `HexagonGlobalScheduler : MachineFunctionPass` is the pass entrypoint. `runOnMachineFunction` gates on `DisablePullUp`, `HexagonSubtarget::usePackets()`, and `skipFunction`, then builds `HexagonGlobalSchedulerImpl`.
- Hidden CLI knobs strongly shape behavior: speculation (`EnableSpeculativePullUp`, `AllowSpeculateLoads`, `SpeculateNonPredInsn`), local same-BB pull-up (`EnableLocalPullUp`), unlikely-path processing (`AllowUnlikelyPath`), dual-jump formation (`PerformDualJumps`), dependency-breaking (`AllowDependentPullUp`), loop peeling (`AllowBBPeelPullUp`), preserving compounds/duplexes, packet restrictions (`OneFloatPerPacket`, `OneComplexPerPacket`), candidate queue sizes, and post-pass cleanup (`PostPullUpOpt`).
- Statistics: `HexagonNumPullUps`, `HexagonNumDualJumps`.
- Core state types:
  - `PullUpCandidate` records a candidate instruction, home bundle, dependency flag, cost, and backtrack path.
  - `PullUpState` tracks the current underfilled “home” bundle and its candidate list.
  - `HexagonGlobalSchedulerImpl : HexagonPacketizerList` owns region formation, packet-resource checks, dependency analysis, movement, liveness repair, and CFG cleanup.

Dependencies and analysis inputs:
- Relies on Hexagon target hooks heavily: `HexagonInstrInfo`, `HexagonRegisterInfo`, `HexagonSubtarget`, packetizer/DFA resources, branch analysis, duplex/compound classification, `.new/.old` opcode transforms, and branch-range checks.
- Requires LLVM machine analyses: dominators, loop info, alias analysis, branch probability, block frequency, machine dominator tree.
- Uses `TargetSchedModel` for latency/stall checks (`canCauseStall`), alias analysis for memory reordering (`MIsNeedChainEdge`), and per-BB approximate layout offsets (`BlockToInstOffset`) for jump-range/extender decisions.

Integration role:
- `formPullUpRegions` creates trace-like regions with no side entrances, guided by successor edge frequency and CFG shape.
- `performPullUp` scans underfilled packets/instructions, builds candidate sets, scores them, and calls `MoveMItoBundle` for the best viable move.
- `MoveMItoBundle` is the core legality engine: it may predicate an instruction, speculate it, enforce bundle resource limits, preserve compound/duplex structure, handle dual jumps, update kill flags, re-bundle source/target packets, and call `MoveAndUpdateLiveness`.
- `performPullUpCFG` handles a special single-BB loop peeling optimization.
- `performExposedOptimizations` removes empty blocks and simplifies branches/dual jumps after pull-up.

Key legality/behavior rules visible here:
- Pull-up is conservative around calls, barriers, inline asm, EH labels, indirect branches, ordered/unmodeled memory ops, volatile/unsafe MMOs, HVX vector instructions, and some loop/jump range cases.
- Packet insertion checks are stricter than serial dependence checks: `canAddMIToThisPacket` rejects swaps, multiple defs, immediate use-after-def without legal `.new` conversion, compound/duplex destruction, loop/NVJ hazards, store/memop conflicts, speculative instruction stacking, and aliasing memory pairs.
- Speculation is gated by path-sensitive liveness/def-use checks (`canMIBeSpeculated`) and is especially restrictive for loads/stores and side effects.
- Branch-sensitive movement uses `AnalyzeBBBranches`, predication, and branch inversion/target rewrites to preserve CFG meaning.

Risks and fragile areas:
- The file itself states liveness is broken for later passes; this implementation compensates locally with `updateKillAlongThePath` and region liveness updates, but correctness is delicate.
- Many comments mark underimplemented or heuristic behavior: multi-memory operands, speculative cases, dual-jump corner cases, three-way branching, unusual CFG layouts, and range/layout estimation.
- Packet/bundle surgery is mutation-heavy (`finalizeBundle`, `erase`, `splice`, rebundling, header replacement); iterator invalidation is a recurring concern and explicitly handled in places like `updatePredecessors`.
- Code layout reasoning is approximate (`SafetyBuffer`, estimated block offsets), so jump-range/extender logic is heuristic rather than exact.
- Several decisions are target-specific and encoded here instead of lower-level Hexagon target files, noted by comments such as the dual-jump helpers “belong in `HexagonInstrInfo.cpp`”.

Study notes:
- Read the control flow in this order: `runOnMachineFunction` -> `formPullUpRegions` -> `performPullUp` -> `findPullUpCandidates` / `tryMultipleInstructions` -> `MoveMItoBundle` -> `MoveAndUpdateLiveness`.
- For legality, focus on four functions first: `canThisMIBeMoved`, `canAddMIToThisPacket`, `canMIBeSpeculated`, `ReorderDependencyTest`.
- For CFG effects, study `AnalyzeBBBranches`, `UpdateCFG`, `optimizeBranches`, `removeRedundantBranches`, and `optimizeDualJumps`.
- For Hexagon-specific behavior, note the dependence on duplex/compound group queries, `.new/.old` opcode conversion, loop packet restrictions, and constant extender accounting via fake `Ext`/`Nop` instructions.
