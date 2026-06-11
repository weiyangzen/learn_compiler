# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeVGPRLiveRange.cpp

Source group: `group-006461-059549c4fb5c`
Grouped report: `Docs/researches/groups/group-006461-059549c4fb5c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIOptimizeVGPRLiveRange.cpp`
- Purpose: rewrites SSA/live-variable structure so VGPR/AGPR values used only on mutually exclusive divergent paths or waterfall iterations do not appear live across the whole region.
- Important symbols:
  - If/else path handling: `getElseTarget`, `collectElseRegionBlocks`, `collectCandidateRegisters`, `optimizeLiveRange`, `updateLiveRangeInThenRegion`, `updateLiveRangeInElseRegion`.
  - Waterfall handling: `collectWaterfallCandidateRegisters`, `optimizeWaterfallLiveRange`.
- Core technique: insert PHIs carrying original value on one path and `undef` on the mutually exclusive path, then retarget uses so `LiveVariables` can kill the original register earlier.
- Dependencies: `LiveVariables`, `MachineDominatorTree`, `MachineLoopInfo`, `MachineRegisterInfo`, `SIInstrInfo`/`SIRegisterInfo`, AMDGPU structurization opcodes like `SI_IF`, `SI_ELSE`, `SI_WATERFALL_LOOP`.
- Integration role: machine-SSA optimization that preserves CFG but intentionally clears `NoPHIs` property; helps register allocation by teaching it about EXEC-based mutual exclusion that ordinary liveness cannot infer.
- Risks/study notes: correctness relies on same-loop-level defs, no live-out after endif/loop, and careful PHI handling. The pass directly edits `LiveVariables` state, so any missed alive-block or kill transfer would miscompile later RA.
