# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsAArch64NeonSVEBridge_cg.def

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsAArch64NeonSVEBridge_cg.def`
- Purpose: codegen-side mapping from SVE/Neon bridge builtin names to LLVM intrinsic mapping helpers/type flags.
- Important symbols/configuration: under `#ifdef GET_SVE_LLVM_INTRINSIC_MAP`, repeated `SVEMAP2(name, SVETypeFlags::EltTy...)` entries mirroring the builtin names from the `.def` file.
- Dependencies/integration: this is the companion mapping table for code generation; it ties semantic builtin IDs/names to LLVM intrinsic selection with element-type metadata.
- Risks/study notes: this file must stay in lockstep with `BuiltinsAArch64NeonSVEBridge.def`; any missing or mismatched entry would surface as codegen holes or wrong intrinsic dispatch. The mapping is type-flag based only, so shape/name consistency is critical.
