# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerI1Copies.cpp

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerI1Copies.cpp`
Purpose: lowers machine-level `vreg_1` i1 values crossing basic blocks into scalar lane-mask registers and mask-merging operations. It also handles copies between i1, lane masks, and vector regs.

Important symbols/configuration:
- `Vreg1LoweringHelper` derives from `AMDGPU::PhiLoweringHelper` and implements SelectionDAG-specific lowering hooks.
- `PhiIncomingAnalysis` analyzes which phi incomings can be used directly versus merged with prior lane masks.
- `LoopFinder` detects loop shapes requiring conservative SSA-updater-based mask merging.
- `lowerCopiesFromI1`, `lowerPhis`, `lowerCopiesToI1` are the three main phases.
- Helper APIs: `insertUndefLaneMask`, `createLaneMaskReg`, `buildMergeLaneMasks`, `getSaluInsertionAtEnd`, `isConstantLaneMask`.
- `runFixI1Copies` skips GlobalISel-selected functions (`MF.getProperties().hasSelected()`).

Dependencies:
- Dominator and postdominator trees are required.
- Uses `MachineIDFSSAUpdater` / `MachineSSAUpdater` style infrastructure to synthesize merged lane-mask SSA.
- AMDGPU lane-mask constants and register-class knowledge drive instruction selection.

Integration role:
- Bridges CFG-crossing i1 semantics into the wave-mask representation expected by AMDGPU backend passes.
- Handles PHIs before other defs because phi lowering can eliminate later copy work.
- New PM and legacy pass wrappers are provided.

Risks:
- Loop handling is intentionally conservative and explicitly admits irreducible-cycle limitations.
- `buildMergeLaneMasks` contains constant-folding and EXEC-masking shortcuts; bugs here can invert or over-approximate active lanes.
- The pass changes register classes in-place from `VReg_1RegClass` to wave-mask SGPR classes; downstream code must already tolerate that representation.
- Comments note this is SelectionDAG-only; applying the same assumptions elsewhere would be wrong.

Study notes:
- The key conceptual split is “source-like phi incoming” versus “needs merge with previous wave state”.
- `LoopFinder` is worth reading carefully; it explains why generic LoopInfo is insufficient for this CFG-sensitive lane-mask problem.
- The only original i1-def/use opcodes assumed here are `COPY`, `PHI`, and `IMPLICIT_DEF`.
