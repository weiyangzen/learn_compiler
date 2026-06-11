# Research: sources/llvm-project/clang/include/clang/Basic/Builtins.h

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Builtins.h`
- Purpose: core builtin metadata API for target-independent and target-specific builtins.
- Important symbols: `LanguageID`, `HeaderDesc`, `Builtin::ID`, `Builtin::Info`, `InfosShard`, string-table macros, `Builtin::Context`, `evaluateRequiredTargetFeatures`, and `BuiltinTemplateKind`.
- Dependencies/integration: consumes generated `Builtins.inc`, `BuiltinHeaders.def`, and `BuiltinTemplates.inc`; uses LLVM `StringTable`, `ArrayRef`, `StringMap`, `Triple`. `Context` is the operational lookup layer used by semantic analysis and codegen selection.
- Risks: the string-table scheme stores lengths first and converts them to offsets via `MakeInfos`; generator and consumer must agree perfectly. Many semantic properties are inferred by scanning encoded attribute/type strings, so malformed table data can silently skew diagnostics or codegen decisions.
- Study notes: `BuiltinShards`/`TargetShards` show a deliberate scaling design: builtin metadata is partitioned rather than kept in one global table. Aux-target ID rebasing is important for offloading/multi-target flows.
