# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerI1Copies.h

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILowerI1Copies.h`
Purpose: interface for reusable lane-mask phi lowering utilities plus the new-pass-manager declaration for `SILowerI1Copies`.

Important symbols/configuration:
- `AMDGPU::Incoming` models one phi incoming: source reg, block, optionally merged `UpdatedReg`.
- `createLaneMaskReg`.
- `AMDGPU::PhiLoweringHelper` abstract base class encapsulating common lane-mask phi lowering algorithm, with virtual hooks for frontend-specific behavior.
- Utilities: `lowerPhis`, `isConstantLaneMask`, `getSaluInsertionAtEnd`, register-attribute initialization, `isLaneMaskReg`.
- Pure virtual hooks: `markAsLaneMask`, `getCandidatesForLowering`, `collectIncomingValuesFromPhi`, `replaceDstReg`, `buildMergeLaneMasks`, `constrainAsLaneMask`.

Dependencies:
- Includes AMDGPU lane-mask utils, subtarget info, machine CFG/register headers, `MachineSSAUpdater`.

Integration role:
- Shared infrastructure used by the `.cpp` helper to lower divergent i1 PHIs/copies.

Risks:
- The abstraction assumes wave-sized SGPR masks are the target representation.
- `LaneMaskRegAttrs` must be initialized correctly before creating replacement virtual registers.

Study notes:
- This header carries most of the algorithmic API contract; the `.cpp` provides one concrete implementation.
