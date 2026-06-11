# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSearchableTables.td

Source group: `group-006443-fab085a3de21`
Grouped report: `Docs/researches/groups/group-006443-fab085a3de21_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUSearchableTables.td`
- Purpose: TableGen source for several generated searchable tables used by the AMDGPU backend.
- Major table families:
  - `RsrcIntrinsics`: maps resource intrinsics to intrinsic id, resource-argument index, and image/non-image bit.
  - `Gfx9BufferFormat`, `Gfx10BufferFormat`, `Gfx11PlusBufferFormat`: encode format id, bits/component, component count, numeric format, and data format, with reverse `SearchIndex` lookups by `Format`.
  - `SourcesOfDivergence`: enumerates intrinsics treated as divergent sources.
  - `UniformIntrinsics`: enumerates intrinsics always treated as uniform.
  - `AMDGPUImageDMaskIntrinsicTable`: primary-key table for image dmask intrinsics.
- Important configuration/data: huge literal format tables distinguish GFX9, GFX10, and GFX11+ encodings; `multiclass Gfx10PlusBufferFormat` shares entries across GFX10 and GFX11+ where encodings match.
- Dependencies: TableGen `GenericTable`/`SearchIndex` machinery plus AMDGPU intrinsic lists defined elsewhere (`AMDGPUBufferIntrinsics`, `AMDGPUMFMAIntrinsics*`, etc.).
- Integration role: centralizes target-specific lookup data so C++ backend code can use generated search helpers rather than hand-maintained switches/maps.
- Risks: these tables are ABI/codegen sensitive. Wrong numeric encodings or misplaced divergence/uniform classifications can silently miscompile resource setup, format decoding, or uniformity reasoning.
- Study notes: this file is mostly declarative. The most useful reading pattern is to match table names like `lookupSourceOfDivergence` or `getGfx10BufferFormatInfo` with generated C++ consumers elsewhere.
