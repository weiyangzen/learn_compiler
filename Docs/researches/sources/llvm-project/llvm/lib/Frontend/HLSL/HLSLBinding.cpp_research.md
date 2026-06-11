# Research: sources/llvm-project/llvm/lib/Frontend/HLSL/HLSLBinding.cpp

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/Frontend/HLSL/HLSLBinding.cpp`
- Implements register-space allocation and overlap tracking for HLSL resource bindings.
- `BindingInfo::findAvailableBinding` routes by `dxil::ResourceClass` and space into `BindingSpaces` / `RegisterSpace`, then asks for a slot range of requested size (`-1` means unbounded array).
- `BindingSpaces::getOrInsertSpace` preserves sorted spaces; `RegisterSpace::findAvailableBinding` consumes from `FreeRanges`, handling unbounded arrays specially and advancing lower bounds for allocated fixed-size ranges.
- `BindingInfoBuilder::calculateBindingInfo` sorts/stable-deduplicates collected `Bindings`, then walks them to construct remaining free ranges while reporting overlaps through a callback. `findOverlapping` later locates the conflicting binding.
- Dependencies are mostly ADT helpers (`stable_sort`, `unique`) plus types from the HLSL binding header and DXIL resource classes.
- Risks/study notes: free-range math is subtle around `~0u` sentinel bounds and partially overlapping ranges; overlap reporting is callback-driven rather than error-returning, so callers must enforce diagnostics/policy themselves.
