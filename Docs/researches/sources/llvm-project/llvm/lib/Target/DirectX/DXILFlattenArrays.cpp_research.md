# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILFlattenArrays.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILFlattenArrays.cpp`
- Purpose: flattens multidimensional arrays into one-dimensional arrays and rewrites GEP chains accordingly.
- Important symbols: `DXILFlattenArraysVisitor`, `GEPInfo`, `isMultiDimensionalArray`, `getElementCountAndType`, `visitGetElementPtrInst`, `flattenGlobalArrays`, `transformInitializer`.
- Transformation logic: replaces multidimensional array allocas/globals with flattened arrays, computes cumulative byte offsets for GEP chains with `collectOffset`, then collapses chains into a single GEP into the flattened root.
- Dependencies: `DataLayout`, `GEPOperator`, constant-expression rewriting, and dead-instruction cleanup.
- Integration role: array-shape legalization pass for DirectX backend restrictions and simpler downstream pointer math.
- Risks/study notes: struct-containing GEP chains are intentionally unsupported; flattening assumes element byte size is a power of two when computing indices; constant-expression GEPs are eagerly materialized into instructions.
