# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetObjectFile.h

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonTargetObjectFile.h`
Purpose: interface for Hexagon-specific ELF section selection and small-data policy. Important APIs are `SelectSectionForGlobal`, `getExplicitSectionGlobal`, `isGlobalInSmallSection`, `isSmallDataEnabled`, `getSmallDataSize`, `shouldPutJumpTableInFunctionSection`, and `getLutUsedFunction`.

Dependencies/integration: derives from `TargetLoweringObjectFileELF` and stores dedicated `.sdata`/`.sbss` section handles. Study note: private helpers split policy between size discovery, small-section selection, and lookup-table placement, matching the implementation layering in the `.cpp`.
