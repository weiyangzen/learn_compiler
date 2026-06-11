# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsAArch64Base.td

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsAArch64Base.td`
- Purpose: defines the reusable TableGen classes for AArch64 builtin declarations.
- Important symbols: `AArch64Prefix` (`"__builtin_arm_"`), `AArch64Builtin`, `AArch64NoPrefixBuiltin`, `AArch64TargetBuiltin`, `AArch64NoPrefixTargetLibBuiltin`.
- Dependencies/integration: includes `BuiltinsBase.td`; the classes mainly pre-fill `Spellings`, `Prototype`, and `RequiredNamePrefix`, reducing boilerplate in `BuiltinsAArch64.td`.
- Risks/study notes: prefix policy is centralized here, so changing `AArch64Prefix` would globally rewrite builtin naming expectations; target-vs-lib builtin class choice affects how later generators and lookup code classify the entry.
