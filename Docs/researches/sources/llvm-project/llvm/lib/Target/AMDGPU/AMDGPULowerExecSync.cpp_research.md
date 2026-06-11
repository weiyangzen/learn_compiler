# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerExecSync.cpp

Source group: `group-006437-b75d5ce81609`
Grouped report: `Docs/researches/groups/group-006437-b75d5ce81609_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULowerExecSync.cpp`

- Purpose: despite the filename, this pass focuses on special LDS globals for named barriers (`amdgpu.named.barrier`), assigning encoded IDs/addresses or externalizing them for object-linking workflows.
- Important symbols: `uniquifyGVPerKernel`, `recordLDSAbsoluteAddress`, `lowerExecSyncGlobalVariables`, `handleNamedBarriersForObjectLinking`, `runLowerExecSyncGlobals`, plus legacy/new pass wrappers.
- Dependencies: `AMDGPUMemoryUtils.h` for LDS-use analysis, `CallGraph`, target-pass config, module utils for unique module IDs, and AMDGPU barrier constants.
- Integration role: runs as a module transformation before later LDS lowering / assembly emission stages so named barrier globals carry the metadata format expected downstream (`!absolute_symbol` or `amdgpu.named_barrier.uses` named metadata).
- Risks: the implementation mutates several containers while range-iterating them (`erase` inside loops over maps/sets), which is a code-review hotspot; behavior diverges significantly depending on `EnableObjectLinking`; correctness depends on barrier ID encoding details (`0x802000u | scope << 9 | id << 4`) and global-size assumptions (`/ 16`).
- Study notes: there are two distinct modes. Non-object-linking computes concrete IDs from transitive LDS-use analysis; object-linking instead externalizes globals and emits metadata so the linker can assign IDs later.
