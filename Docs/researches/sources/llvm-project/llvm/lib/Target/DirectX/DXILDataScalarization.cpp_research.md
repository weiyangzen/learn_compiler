# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILDataScalarization.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILDataScalarization.cpp`
- Purpose: legalizes vector-typed data by rewriting vectors and arrays-of-vectors into arrays/scalars.
- Important symbols: `DataScalarizerVisitor`, `equivalentArrayTypeFromVector`, `createArrayFromVector`, `replaceDynamicInsertElementInst`, `replaceDynamicExtractElementInst`, `transformInitializer`, `findAndReplaceVectors`.
- Transformation scope: rewrites allocas/globals/types, fixes `load`/`store`/`gep` constant expressions, scalarizes dynamic `insertelement` and `extractelement` through temporary allocas, and updates initializers recursively.
- Dependencies: heavy use of IR mutation helpers, `InstVisitor`, and constant replacement utilities.
- Integration role: prepares IR for DXIL constraints that disfavor vector memory/object layouts.
- Risks/study notes: many instruction kinds intentionally return `false` and are not transformed; dynamic vector ops are lowered via allocas and rebuilds, which can be expensive and sensitive to dominance/placement assumptions; global replacement avoids `replaceAllUsesWith` because types change.
