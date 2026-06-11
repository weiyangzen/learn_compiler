# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerControlFlow.cpp

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerControlFlow.cpp`
Purpose: lowers AMDGPU pseudo control-flow machine instructions (`SI_IF`, `SI_ELSE`, `SI_END_CF`, loop/break pseudos) into explicit EXEC-mask manipulation and scalar branches.

Important symbols/configuration:
- Hidden option `amdgpu-remove-redundant-endcf` controls `EnableOptimizeEndCf`.
- `SILowerControlFlow` owns lowering state: `LIS`, `LV`, dominator/postdominator trees, `LoweredEndCf`, `LoweredIf`, `KillBlocks`, `RecomputeRegs`, lane-mask constants `LMC`.
- Main lowering methods: `emitIf`, `emitElse`, `emitIfBreak`, `emitLoop`, `emitEndCf`.
- Cleanup/analysis helpers: `hasKill`, `isSimpleIf`, `skipIgnoreExecInstsTrivialSucc`, `skipToUncondBrOrEnd`, `combineMasks`, `findMaskOperands`, `removeMBBifRedundant`, `optimizeEndCf`.
- `process` dispatches pseudo opcodes and then opportunistically folds adjacent mask operations.

Dependencies:
- AMDGPU lane-mask op selection via `AMDGPULaneMaskUtils` / `LaneMaskConstants`.
- Optional liveness/interval analyses are updated incrementally when available.
- Uses dominator/postdominator trees when splitting/removing blocks.

Integration role:
- Converts wave-level control flow into explicit EXEC updates expected by later codegen.
- Attempts to preserve `LiveIntervals`, `LiveVariables`, dominator trees, postdominator trees, slot indexes, and block frequency info.
- Handles special cases for kill/demote semantics so some IF simplifications are disabled when unsafe.

Risks:
- EXEC/SCC liveness is delicate; the pass manually updates or recomputes intervals for touched regs.
- `optimizeEndCf` removes restore operations only for a constrained pattern; mistakes here would silently mis-handle saved EXEC masks.
- Block splitting/removal updates CFG analyses in-place; stale analyses would be hard to diagnose.
- Correctness depends on the assumption that pseudo-CF semantics map cleanly to lane-mask operations for the active wave model.

Study notes:
- The emitted patterns mirror the comment block at the top; read `emitIf` and `emitElse` first.
- `combineMasks` is a local peephole that flattens nested `S_AND`/`S_OR` with EXEC-like operands.
- `KillBlocks` is precomputed to prevent unsafe “simple if” lowering when kill/demote can affect control-flow semantics.
