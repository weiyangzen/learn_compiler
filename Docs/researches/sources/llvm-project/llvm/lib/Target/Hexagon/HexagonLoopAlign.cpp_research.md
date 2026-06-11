# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoopAlign.cpp

Source group: `group-006513-33bd2c5fad22`
Grouped report: `Docs/researches/groups/group-006513-33bd2c5fad22_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLoopAlign.cpp`
- Purpose: sets 32-byte preferred alignment on small, profitable single-basic-block loops.
- Important symbols/config: hidden CLI knobs `disable-hexagon-loop-align`, `hexagon-hvx-loop-align-limit-ub`, `hexagon-tiny-loop-align-limit-ub`, `hexagon-loop-align-limit-ub/lb`, bundle limits, and `hexagon-loop-edge-threshold`.
- Core logic: `isSingleLoop` requires a self-successor and exactly two successors; `shouldBalignLoop` counts non-debug instructions, bundles, and HVX presence until `endloop`; `attemptToBalignSmallLoop` uses `MBFI * MBPI` back-edge frequency to decide profitability, then calls `MBB.setAlignment(Align(32))`.
- Dependencies: `MachineBranchProbabilityInfo`, `MachineBlockFrequencyInfo`, `HexagonSubtarget`, `TargetMachine` opt level.
- Integration role: target micro-optimization gated by subtarget (`tiny core`, HVX) and codegen optimization level.
- Risks: only handles simple self-loop shape; count stops at `endloop`; alignment decision is heuristic-heavy and CLI-tunable, so profitability can shift by workload or packetizer behavior.
- Study notes: check pipeline placement relative to block layout/branch relaxation, since later code motion could reduce the value of the alignment hint.
