# Research: sources/llvm-project/clang/lib/AST/StmtIterator.cpp

Source group: `group-004837-a595f9c8af20`
Grouped report: `Docs/researches/groups/group-004837-a595f9c8af20_research.md`

## `sources/llvm-project/clang/lib/AST/StmtIterator.cpp`
- Purpose: internal stepping logic for statement iterators when traversing declarations that may hide variable-length array size expressions or initializers.
- Important symbols:
  - `FindVA`: walks nested array element types to find the first `VariableArrayType` with a size expression.
  - `StmtIteratorBase::NextVA`, `NextDecl`, `HandleDecl`, `GetDeclExpr`: state machine for switching between VLA size expressions and decl initializers.
  - Constructors for decl-group mode and `sizeof(type-with-VLA)` mode encode iterator mode into `RawVAPtr`.
- Dependencies:
  - Uses `Decl`, `Type`, `VariableArrayType`, `VarDecl`, `TypedefNameDecl`, `EnumConstantDecl`.
- Integration role:
  - Supports child iteration / CFG-style traversal over decl-related embedded expressions that are not direct stmt children in the obvious way.
- Risks:
  - Iterator mode is pointer-tag encoded in `RawVAPtr`; correctness depends on invariant preservation.
  - Only the visible decl kinds are handled; extending decl expression coverage requires updating `HandleDecl`.
- Study notes:
  - The key idea is that declaration traversal must surface both initializer expressions and VLA bound expressions in a stable order.
