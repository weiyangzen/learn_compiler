# Research: sources/llvm-project/llvm/include/llvm/TargetParser/AMDGPUTargetParser.def

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/AMDGPUTargetParser.def`
- Purpose: X-macro data table for AMDGPU/R600 GPU names, aliases, ISA versions, and default feature masks.
- Important symbols: `R600_GPU`, `R600_GPU_ALIAS`, `AMDGCN_GPU`, `AMDGCN_GPU_ALIAS` entries; generic targets are explicitly listed at the end with special comments.
- Dependencies: consumed by `AMDGPUTargetParser.h` via macro re-expansion to populate enums and likely implementation tables elsewhere.
- Integration role: single-source catalog for canonical GPU strings like `gfx90a`, `gfx1100`, aliases like `tahiti`, and default feature sets such as `FEATURE_XNACK`, `FEATURE_WAVE32`, `FEATURE_WGP`.
- Risks/study notes: comments warn that generic target handling is intentionally approximate and should not be used as a definitive feature oracle. The feature masks are frontend-facing defaults, not full hardware descriptions.
