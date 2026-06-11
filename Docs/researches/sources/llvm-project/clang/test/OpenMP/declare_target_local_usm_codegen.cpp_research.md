# Research: sources/llvm-project/clang/test/OpenMP/declare_target_local_usm_codegen.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_local_usm_codegen.cpp`
- Purpose: proves `declare target local` is unaffected by `#pragma omp requires unified_shared_memory`, unlike `enter` variables.
- Important symbols/config: `local_var` marked `local`, `enter_var` marked `enter`; `HOST/DEVICE` checks assert absence of `*_decl_tgt_ref_ptr` and offload entry for `local_var`, but presence for `enter_var`; `use_vars()` drives both inside a `target` region.
- Dependencies/integration: relies on USM mode plus host/device split compilation; compares two lowering strategies in the same file.
- Risks/study notes: negative checks (`NOT`) are the key contract here; this catches accidental reuse of enter-variable lowering for local variables.
