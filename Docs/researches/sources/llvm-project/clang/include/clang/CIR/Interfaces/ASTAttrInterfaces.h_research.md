# Research: sources/llvm-project/clang/include/clang/CIR/Interfaces/ASTAttrInterfaces.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Interfaces/ASTAttrInterfaces.h`
Purpose: public include for generated CIR attribute interfaces over Clang AST-backed attrs. Important symbol: generated `ASTAttrInterfaces.h.inc`. Dependencies: MLIR attributes plus Clang AST attr/decl/template headers. Integration role: exposes typed MLIR attr interface methods that forward into underlying Clang AST nodes. Risks/study notes: heavy AST includes imply this header is relatively expensive; the actual interface surface is defined in the `.td`.
