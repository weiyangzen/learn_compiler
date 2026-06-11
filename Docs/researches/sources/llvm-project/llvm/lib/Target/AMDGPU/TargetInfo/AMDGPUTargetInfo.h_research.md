# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/TargetInfo/AMDGPUTargetInfo.h

Source group: `group-006464-c62c69fb5bc9`
Grouped report: `Docs/researches/groups/group-006464-c62c69fb5bc9_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/TargetInfo/AMDGPUTargetInfo.h`
Purpose: Public declaration header for AMDGPU target-info entry points.

Important symbols/configuration:
- Forward declares `class Target`.
- Declares `getTheR600Target()` and `getTheGCNTarget()` in namespace `llvm`.

Dependencies:
- No heavy includes; intentionally lightweight for target-info consumers.

Integration role:
- Shared interface used by the `.cpp` target-registration unit and any callers needing access to AMDGPU `Target` singletons.

Risks:
- Minimal surface area; main risk is declaration/definition mismatch if target names or signatures change elsewhere.

Study notes:
- This file only exposes the two target handles; all registration behavior lives in the `.cpp`.
