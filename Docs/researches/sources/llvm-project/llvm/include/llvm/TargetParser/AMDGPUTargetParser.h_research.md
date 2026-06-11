# Research: sources/llvm-project/llvm/include/llvm/TargetParser/AMDGPUTargetParser.h

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/AMDGPUTargetParser.h`
- Purpose: public AMDGPU parser API for GPU kinds, ISA versions, and default feature map construction.
- Important symbols: `GPUKind` enum populated from the `.def`, `IsaVersion`, `ArchFeatureKind` bitmask enum, `FeatureError`, and APIs like `parseArchAMDGCN`, `parseArchR600`, `getIsaVersion`, `fillAMDGPUFeatureMap`.
- Dependencies: the `.def` file drives the enum layout; interfaces use `Triple`, `StringMap<bool>`, and string utilities.
- Integration role: translates GPU names and aliases into canonical enums/ISA tuples and computes default target-feature states for frontend/backend consumers.
- Risks/study notes: `ArchFeatureKind` is explicitly incomplete (“just things needed from the frontend driver”), so callers should not treat it as a complete architectural model. `fillAMDGPUFeatureMap` returns both an error code and offending feature string, which suggests user-input validation is part of its contract.
