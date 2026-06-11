# Research: sources/llvm-project/clang/include/clang/Basic/HLSLIntangibleTypes.def

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/HLSLIntangibleTypes.def`
- Purpose: X-macro list of HLSL builtin “intangible” types, meaning types without a normal compile-time object/value representation.
- Important symbols/configuration: currently only `HLSL_INTANGIBLE_TYPE(__hlsl_resource_t, HLSLResource, HLSLResourceTy)`.
- Dependencies: includer must define `HLSL_INTANGIBLE_TYPE`; comments indicate mappings to `BuiltinType::Id` and `ASTContext` singleton IDs.
- Integration role: shared source for generating/declaring builtin HLSL type support in parser/AST/type systems.
- Risks/study notes: even a one-line table like this is schema-defining; adding entries expands builtin type space and requires all includers to handle them consistently.
