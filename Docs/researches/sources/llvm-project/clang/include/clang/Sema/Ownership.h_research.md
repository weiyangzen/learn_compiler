# Research: sources/llvm-project/clang/include/clang/Sema/Ownership.h

Source group: `group-004810-e96ed7debe46`
Grouped report: `Docs/researches/groups/group-004810-e96ed7debe46_research.md`

## `sources/llvm-project/clang/include/clang/Sema/Ownership.h`
Purpose: lightweight parser/Sema ownership bridge for opaque semantic pointers and tri-state parse results (`usable` / `unset` / `invalid`).

- Important symbols: `OpaquePtr`, `UnionOpaquePtr`, `ActionResult`, `ParsedType`, `ExprResult`, `StmtResult`, `TypeResult`, `DeclResult`, and helper constructors like `ExprError()` / `StmtEmpty()`.
- Configuration/encoding details: `ActionResult` has a generic form plus a compressed specialization using low pointer bits when `IsResultPtrLowBitFree` is true; specializations are provided for `Expr*`, `Stmt*`, `CXXBaseSpecifier*`, and `CXXCtorInitializer*`.
- Dependencies: AST parser-facing types (`Expr`, `Stmt`, `Decl`, `QualType`, `TemplateName`, `TemplateParameterList`), LLVM pointer traits, and diagnostics builders.
- Integration role: lets the parser traffic in semantic objects without requiring full type knowledge, and gives parse actions a standard error propagation mechanism that avoids exceptions and distinguishes absent nodes from invalid ones.
- Risks: correctness depends on pointer-alignment assumptions for compressed `ActionResult`; `OpaquePtr` intentionally erases type information, so misuse is easy if callers mix pointer categories.
- Study notes: understand this before reading `ParsedAttr.h` and `ParsedTemplate.h`; those headers rely on `ParsedType`, `ParsedTemplateTy`, and `ActionResult` idioms heavily.
