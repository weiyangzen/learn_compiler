# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SILoadStoreOptimizer.h

Source group: `group-006459-46db136ffbbd`
Grouped report: `Docs/researches/groups/group-006459-46db136ffbbd_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SILoadStoreOptimizer.h`
Purpose: public declaration for the new-pass-manager wrapper around the load/store optimizer.

Important symbols/configuration:
- `SILoadStoreOptimizerPass : OptionalPassInfoMixin<...>`.
- `run(MachineFunction &, MachineFunctionAnalysisManager &)`.
- `getRequiredProperties()` requires machine SSA.

Dependencies:
- Only includes `llvm/CodeGen/MachinePassManager.h`; implementation details stay in the `.cpp`.

Integration role:
- New PM entrypoint for the optimizer implemented in `SILoadStoreOptimizer.cpp`.

Risks:
- Header is minimal; behavioral changes belong in the `.cpp`. Any pass-pipeline assumptions must stay synchronized with `getRequiredProperties()`.

Study notes:
- This file is purely API surface for pass registration/use.
