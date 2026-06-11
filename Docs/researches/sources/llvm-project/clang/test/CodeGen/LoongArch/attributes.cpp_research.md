# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/attributes.cpp

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/attributes.cpp`
- Purpose: tests `__attribute__((model(...)))` lowering on LoongArch globals/templates to LLVM `code_model` strings.
- Important symbols/integration: globals `v1`-`v6`, template static `v4<T>`, and mappings `normal -> "small"`, `medium -> "medium"`, `extreme -> "large"`. Study note: this is mostly attribute parsing and IR metadata attachment, including template instantiation behavior.
