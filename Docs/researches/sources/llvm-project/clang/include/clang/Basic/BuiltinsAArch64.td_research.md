# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsAArch64.td

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsAArch64.td`
- Purpose: AArch64-specific builtin database layered on top of the generic builtin schema.
- Important symbols/configuration: includes `BuiltinsAArch64Base.td`; defines builtin groups for barriers/hints, bit ops, CRC32, MTE, FP rounding, random numbers, LS64, GCS, system registers, SME state, and a large MS-compatible intrinsic surface gated by `Header = "intrin.h"` and `Languages = "ALL_MS_LANGUAGES"`.
- Dependencies/integration: uses class helpers like `AArch64Builtin`, `AArch64TargetBuiltin`, `AArch64NoPrefixTargetLibBuiltin`; many entries carry `Features = "..."` for target-feature gating and `RequireDeclaration` for header-mediated exposure.
- Risks: feature strings (`crc`, `mte`, `v8.3a`, `rand`, `ls64`, `gcs`) must align with target-feature evaluation logic. MS intrinsic coverage here is declaration-heavy and easy to desynchronize from actual platform headers or codegen support.
- Study notes: the file mixes three exposure models: prefixed compiler builtins, no-prefix runtime/library builtins, and target builtins requiring feature checks. That split is central to understanding how user spellings map into Clang internals.
