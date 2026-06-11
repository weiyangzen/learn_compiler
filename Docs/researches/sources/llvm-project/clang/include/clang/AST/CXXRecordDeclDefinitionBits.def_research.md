# Research: sources/llvm-project/clang/include/clang/AST/CXXRecordDeclDefinitionBits.def

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/CXXRecordDeclDefinitionBits.def`
Purpose: macro database defining packed bitfields stored on `CXXRecordDecl::DefinitionData`, including width and ODR merge policy for each property. It captures class traits, special-member state, constexpr/triviality facts, inheritance/layout flags, HLSL/PFP bits, and merge semantics (`NO_MERGE` vs `MERGE_OR`). Integration role: this file is a compact schema for class-definition state that downstream code generation or AST merging logic expands elsewhere. Risks/study notes: the merge policy comments are as important as the field names; this file is effectively part of Clang’s ODR behavior specification for record metadata.
