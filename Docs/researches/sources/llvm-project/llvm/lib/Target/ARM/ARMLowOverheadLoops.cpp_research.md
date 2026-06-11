# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMLowOverheadLoops.cpp

Source group: `group-006482-0c67b1b72eab`
Grouped report: `Docs/researches/groups/group-006482-0c67b1b72eab_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLowOverheadLoops.cpp`
- Purpose: final ARMv8.1-M low-overhead loop lowering pass. It replaces loop pseudos (`t2*LoopStart`, `t2LoopDec`, `t2LoopEnd`) with real `DLS/WLS/LE` or tail-predicated `DLSTP/WLSTP/LETP` instructions, or reverts back to normal compare/sub/branch sequences when constraints fail.
- Important symbols/config:
  - CLI knobs: `arm-loloops-disable-tailpred` and `arm-disable-omit-dls`.
  - Main model types: `LowOverheadLoop`, `VPTState`, `VPTBlock`, `PostOrderLoopTraversal`.
  - Major methods: `ValidateTailPredicate`, `ValidateLiveOuts`, `ValidateMVEInst`, `ConvertVPTBlocks`, `ExpandLoopStart`, `Expand`, `Revert*`.
  - Pass requires `NoVRegs` and `TracksLiveness`; depends on `MachineLoopInfo` and `ReachingDefInfo`.
- Dependencies:
  - Uses ARM/MVE-specific predicates and pseudos from `MVETailPredUtils.h`, `Thumb2InstrInfo.h`, `ARMBasicBlockInfo.h`.
  - Relies on block offsets/ranges from `ARMBasicBlockUtils`, full reaching-def queries, and liveness recomputation helpers.
  - Tail-predication logic is tied to `VPR` semantics, `VCTP`, `VPT/VPST`, and MVE instruction flags (`ValidForTailPredication`, `HorizontalReduction`, `DoubleWidthResult`, etc.).
- Integration role:
  - Must run very late because `WLS/LE` branch ranges depend on final layout and block sizes.
  - Handles both successful expansion and cleanup of leftover pseudos in `RevertNonLoops`.
  - After edits, recomputes live-ins/liveness flags and resets `ReachingDefInfo`.
- Risks:
  - Tail predication is intentionally conservative: single-block loops only, no calls, strict VPR/VPT equivalence checks, live-out validation, and branch-range checks.
  - Mis-handling VPR semantics would silently change inactive-lane behavior; the file spends much of its complexity on proving equivalence when removing explicit VPT/VCTP structure.
  - Several transforms rely on safe dead-code removal around IT/VPT blocks; `TryRemove` includes explicit IT-block corruption checks.
- Study notes:
  - The central decision is `Revert` vs normal low-overhead loop vs tail-predicated loop.
  - `ValidateLiveOuts` is the hardest correctness piece: it reasons about “false lanes zero” propagation and which vector results can safely differ internally while preserving observable behavior.
  - `MQPRCopy` is a notable special case: converted either to `VMOVD` pairs for tail-predicated legality or to `MVE_VORR` during general pseudo cleanup.
