# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SIFoldOperands.cpp

Source group: `group-006455-5acb5dcbe9e0`
Grouped report: `Docs/researches/groups/group-006455-5acb5dcbe9e0_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SIFoldOperands.cpp`
Purpose: AMDGPU machine-level peephole/folding pass that propagates copy-like defs, immediates, frame indices, globals, and some AGPR/VGPR reshapes into users after instruction selection. It also performs localized simplifications such as constant folding, clamp/omod sinking, `REG_SEQUENCE` folding, AGPR-PHI/load rewrites, and some opcode morphing to make folds legal.

Important symbols/configuration:
- `FoldableDef`: tagged carrier for a foldable source (`MachineOperand*`, immediate, or frame index), plus original def MI, source register class, and accumulated subreg path. `isOperandLegal` delegates legality to `SIInstrInfo`.
- `FoldCandidate`: deferred mutation record for one use operand, including commutation/shrink metadata.
- `SIFoldOperandsImpl::run`: main block walk; tracks `m0` redundancy, invokes all fold helpers, and preserves CFG only.
- Key helpers: `frameIndexMayFold`, `tryFoldImmWithOpSel`, `updateOperand`, `tryAddToFoldList`, `foldOperand`, `tryConstantFoldOp`, `tryFoldCndMask`, `tryFoldClamp`, `tryFoldOMod`, `tryFoldRegSequence`, `tryFoldPhiAGPR`, `tryFoldLoad`, `tryOptimizeAGPRPhis`.
- Legacy and new PM entry points both require SSA machine functions.

Dependencies:
- Heavy use of `SIInstrInfo`, `SIRegisterInfo`, `SIMachineFunctionInfo`, `GCNSubtarget`, `MachineRegisterInfo`, and AMDGPU opcode/operand naming helpers.
- Relies on liveness queries (`computeRegisterLiveness`), register-class/subreg composition, EXEC-sensitivity checks, and instruction descriptor metadata (`TSFlags`, operand types, named operands).

Integration role:
- Sits late enough to see selected AMDGPU machine ops and exact operand constraints, but before later cleanup can benefit from reduced copies and constantized operands.
- Bridges gaps left by earlier generic/regbank selection phases, especially SGPR/VGPR/AGPR movement, packed-op inline constants, scratch/frame-index addressing, and VOP2/VOP3 encoding choices.

Risks:
- Many transforms are legality-sensitive and mutate opcodes/descriptors speculatively, then revert; bugs here can silently violate operand class, constant-bus, liveness, or EXEC semantics.
- Recursion through `REG_SEQUENCE` uses and deferred copy replacement is complex; iterator/use invalidation is explicitly worked around.
- Several TODO/FIXME notes mark known incompleteness: subreg compose support, temporary `MachineOperand` legality checks, heuristic quality for frame indices, avoiding dummy `IMPLICIT_DEF` replacements, and gfx-specific hacks around 16-bit SGPR handling.

Study notes:
- Read `FoldableDef`/`updateOperand` first; they define the pass’s core value model and mutation rules.
- Then follow `foldOperand` and `tryAddToFoldList` to see how special cases are layered before ordinary folding.
- The AGPR-related helpers (`foldCopyToAGPRRegSequence`, `tryFoldPhiAGPR`, `tryFoldLoad`, `tryOptimizeAGPRPhis`) are a distinct subtheme for matrix/accumulator hardware support.
- `tryConstantFoldOp`, `tryFoldClamp`, and `tryFoldOMod` show post-isel algebraic cleanup tightly coupled to AMDGPU encoding rules.
