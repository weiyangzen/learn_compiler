# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinTemplates.td

Source group: `group-004782-d5a7f1a91298`
Grouped report: `Docs/researches/groups/group-004782-d5a7f1a91298_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinTemplates.td`
- Purpose: TableGen schema for builtin template aliases, especially C++ and HLSL builtin templates.
- Important symbols: `TemplateArg`, `Template`, `Class`, `NTTP`, `BuiltinNTTP`, `BuiltinTemplate`, and concrete defs like `__make_integer_seq`, `__type_pack_element`, `__builtin_common_type`, `__hlsl_spirv_type`, `__builtin_dedup_pack`.
- Dependencies/integration: feeds generated `BuiltinTemplates.inc` and `BuiltinTemplateKind` in `Builtins.h`; encodes template parameter structure, not callable builtins.
- Risks/study notes: template-head modeling is compact but rigid; variadic flags and builtin NTTP pseudo-types (`size_t`, `uint32_t`) are part of the ABI of generated builtin template declarations.
