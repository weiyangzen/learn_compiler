# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILForwardHandleAccesses.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILForwardHandleAccesses.cpp`
- Purpose: forwards resource-handle creation intrinsics through global/stack handle loads, removing redundant loads and stores.
- Important symbols: `forwardHandleAccesses`, `processHandle`, `diagnoseAmbiguousHandle`, `diagnoseHandleNotFound`, `diagnoseUndominatedLoad`, and legacy/new pass wrappers.
- Dependencies: `DominatorTree`, `FindAvailableLoadedValue`, DX resource intrinsics, diagnostics infrastructure.
- Integration role: cleans up handle plumbing produced by earlier lowering, replacing loads of handle globals with the dominating `dx_resource_handlefrombinding` or `...implicitbinding` intrinsic.
- Behavior details: also peeks through stack indirection patterns common at `-O0`, strips lifetime intrinsics around stack copies, and diagnoses ambiguous mappings or undominated replacements instead of silently rewriting.
- Risks/study notes: only specific handle-creation intrinsics are recognized; missing map entries produce diagnostics, not recovery; stack-pattern matching is heuristic.
