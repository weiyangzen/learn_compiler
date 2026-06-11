# Research: sources/llvm-project/clang/include/clang/Basic/TypeNodes.td

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/TypeNodes.td`
- Purpose: TableGen description of Clang AST type node hierarchy and canonical/dependent/sugar metadata.
- Important symbols/configuration: base classes `TypeNode`, `AlwaysDependent`, `NeverCanonical`, `NeverCanonicalUnlessDependent`, `AlwaysCanonical`; concrete defs enumerate most AST types (`BuiltinType`, arrays, vectors, template-related types, Objective-C types, `BitIntType`, `OverflowBehaviorType`, etc.).
- Dependencies/integration: includes `ASTNode.td`; this is schema input for generated AST node support, enabling consistent traversal/introspection and type-class metadata.
- Risks/study notes: comments clarify that “sugar” is not semantically inert in all cases, especially typedef attributes; consumers must not blindly erase non-canonical forms in codegen or semantic checks.
