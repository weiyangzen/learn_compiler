# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILFinalizeLinkage.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILFinalizeLinkage.cpp`
- Purpose: final cleanup pass that internalizes non-exported globals/functions and drops trivially dead functions.
- Important symbols: `finalizeLinkage`, `DXILFinalizeLinkage`, `DXILFinalizeLinkageLegacy`.
- Rules: globals with private linkage or unused externals become `InternalLinkage`; functions that are not intrinsics, not externally visible defaults, and not tagged `"hlsl.shader"` are candidates for internalization.
- Integration role: narrows module visibility before final DXIL packaging/output.
- Risks/study notes: linkage policy is intentionally simple and metadata-driven; dead-function removal happens only after possible internalization.
