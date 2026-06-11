# Research: sources/llvm-project/clang/include/clang/Basic/AMDGPUTypes.def

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Basic/AMDGPUTypes.def`
- Purpose: macro database for AMDGPU-specific builtin types such as opaque resource handles, named barriers, and feature predicates.
- Important symbols/configuration: fallback wrappers for `AMDGPU_OPAQUE_PTR_TYPE`, `AMDGPU_NAMED_BARRIER_TYPE`, and `AMDGPU_FEATURE_PREDICATE_TYPE`, each lowering to `AMDGPU_TYPE`; entries encode width, alignment, and address-space/scope metadata.
- Dependencies/integration: consumed by AST/type-generation code that defines `AMDGPU_TYPE`; like other `.def` files, it is data-only and relies on includer-provided macro behavior. Risks/study notes: widths/alignments are ABI-visible for builtin type layout, and the file assumes `AMDGPU_TYPE` exists before inclusion.
