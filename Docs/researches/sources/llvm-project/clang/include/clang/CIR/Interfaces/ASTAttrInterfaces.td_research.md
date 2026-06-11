# Research: sources/llvm-project/clang/include/clang/CIR/Interfaces/ASTAttrInterfaces.td

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Interfaces/ASTAttrInterfaces.td`
Purpose: defines CIR attribute interfaces for AST-backed metadata. Important symbols: `ASTVarDeclInterface` with default methods `isLocalVarDecl`, `getTLSKind`, `isInline`, and `getTemplateSpecializationKind`, all delegated to `$_attr.getAst()`. Dependencies: MLIR op base TD, Clang `VarDecl`/template specialization concepts through generated C++. Integration role: gives CIR attrs a uniform reflection layer over stored `clang::VarDecl` state. Risks/study notes: interface assumes the implementing attr exposes `getAst()` returning a compatible AST node; type mismatch bugs would surface at generation/compile time rather than runtime.
