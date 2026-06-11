# Research: sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldELFMips.h

Source group: `group-006339-620cba4c5685`
Grouped report: `Docs/researches/groups/group-006339-620cba4c5685_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/Targets/RuntimeDyldELFMips.h`
- Purpose: declaration layer for the ELF/MIPS specialization of `RuntimeDyldELF`.
- Important symbols/configuration: `RuntimeDyldELFMips`, `TargetPtrT`, override of `resolveRelocation`, protected ABI-specific resolvers, and private helpers for evaluation/application.
- Dependencies: inherits from `RuntimeDyldELF`, so it relies on ELF-wide GOT/stub infrastructure plus MIPS ABI flags set in the base.
- Integration role: isolates MIPS-specific relocation semantics from the general ELF backend while still reusing ELF section/symbol/GOT machinery.
- Risks: the public surface is small, but the private API shows N32’s two-phase evaluate/apply model versus O32/N64 direct resolution, which implies subtle ABI branching in callers.
- Study notes: use this as the map for reading the `.cpp`: O32 is 32-bit direct, N32 uses `evaluateRelocation`/`applyRelocation`, N64 handles packed relocation triplets.
