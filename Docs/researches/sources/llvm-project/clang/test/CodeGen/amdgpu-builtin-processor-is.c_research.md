# Research: sources/llvm-project/clang/test/CodeGen/amdgpu-builtin-processor-is.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/amdgpu-builtin-processor-is.c`
Purpose: analogous to the previous file, but for `__builtin_amdgcn_processor_is("gfx...")`. Important symbols/config: `foo`, queried processor strings `gfx900/gfx906/gfx90c/gfx90a/gfx942`, concrete-target trap vs empty kernel behavior, and SPIR-V named boolean spec constants with metadata like `!"is.gfx900"`; integration is target-identity predicate lowering. Risks/study notes: accepted processor naming and SPIR-V symbolic metadata names are part of the observable contract.
