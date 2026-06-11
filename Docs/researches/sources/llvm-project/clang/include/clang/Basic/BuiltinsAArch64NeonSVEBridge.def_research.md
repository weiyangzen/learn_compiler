# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsAArch64NeonSVEBridge.def

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsAArch64NeonSVEBridge.def`
- Purpose: X-macro table for AArch64 SVE/Neon bridge builtins.
- Important symbols/configuration: under `#ifdef GET_SVE_BUILTINS`, repeated `TARGET_BUILTIN(name, type-encoding, "n", "features")` entries for `svget_neonq_*`, `svset_neonq_*`, and `svdup_neonq_*`, with optional `bf16` feature requirements.
- Dependencies/integration: follows the legacy encoded-signature style from `Builtins.def`; likely consumed during generation of builtin enums/info for SVE bridging intrinsics.
- Risks: correctness depends on opaque encoded type strings such as `"V16Scq16Sc"` and `"q8yq8yV8y"`; these are hard to audit manually. One visible oddity is `svdup_neonq_s64` using `"q4iV4i"`, which is worth double-checking against intended lane width semantics.
- Study notes: this file is narrowly scoped data, not behavior. The feature strings show that some bridge operations require both `sve` and `bf16`.
