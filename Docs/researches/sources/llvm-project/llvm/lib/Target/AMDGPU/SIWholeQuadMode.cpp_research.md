# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIWholeQuadMode.cpp

Source group: `group-006463-b486672b0cf2`
Grouped report: `Docs/researches/groups/group-006463-b486672b0cf2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIWholeQuadMode.cpp`
- Purpose: Implements AMDGPU whole-quad/whole-wave execution-state lowering. The pass analyzes where shader code needs `WQM`, `StrictWWM`, `StrictWQM`, or `Exact`, then inserts/save-restores EXEC transitions and lowers related pseudo instructions.
- Important symbols/configuration: State bits are `StateWQM`, `StateStrictWWM`, `StateStrictWQM`, `StateExact`. Analysis state is stored in `InstrInfo`, `BlockInfo`, `StateTransition`, plus worklists over `WorkItem`. Key routines are `scanInstructions`, `analyzeFunction`, `propagateInstruction`, `propagateBlock`, `processBlock`, `lowerBlock`, `lowerKillI1`, `lowerKillF32`, `lowerInitExec`, `lowerLiveMaskQueries`, `lowerCopyInstrs`, and `splitBlock`.
- Dependencies: Uses `GCNSubtarget`, `SIInstrInfo`, `SIRegisterInfo`, `AMDGPULaneMaskUtils`, `LiveIntervals`, dominator/post-dominator trees, calling convention info, and machine CFG/mutation helpers. The pass maintains liveness/maps explicitly through `LIS`.
- Integration role: This is a central AMDGPU machine pass for pixel-shader derivative correctness and exact-mode side-effect control. It recognizes pseudo ops and intrinsics such as `WQM`, `SOFT_WQM`, `STRICT_WWM`, `STRICT_WQM`, `SI_KILL_*`, `SI_DEMOTE_I1`, `SI_INIT_EXEC*`, `SI_PS_LIVE`, and `V_SET_INACTIVE_B32`, and rewrites them into concrete EXEC/livemask operations.
- Risks: The logic is stateful and easy to miscompile if propagation, SCC preservation, or block splitting is wrong. It deliberately updates and preserves `LiveIntervals`, `SlotIndexes`, and dominator structures incrementally; any missed update would destabilize later passes. Exact/WQM transitions also depend on hardware-specific lane-mask opcodes in `LMC`.
- Study notes: The analysis scans blocks in reverse post-order so defs are seen before uses. `LiveMaskReg` starts as `EXEC` but becomes a saved virtual mask if kills/WQM/live-mask queries require it. `processBlock` computes safe transition points, including SCC save/restore handling, and `lowerBlock` does second-phase lowering after transitions are known.
