# Research: sources/llvm-project/llvm/lib/Target/DirectX/CBufferDataLayout.h

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/CBufferDataLayout.h`
- Purpose: public wrapper for querying cbuffer allocation size under normal or legacy layout.
- Important symbols: `CBufferDataLayout`, constructor flag `IsLegacy`, and owned `LegacyCBufferLayout`.
- Integration role: lets other DirectX backend code pick standard `DataLayout` sizing or HLSL legacy packing through one interface.
- Risks/study notes: API surface is intentionally narrow; only size queries are exposed, not per-field offset queries.
