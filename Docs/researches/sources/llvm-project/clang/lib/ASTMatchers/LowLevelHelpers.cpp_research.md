# Research: sources/llvm-project/clang/lib/ASTMatchers/LowLevelHelpers.cpp

Source group: `group-004842-ecbc9dbf6cb4`
Grouped report: `Docs/researches/groups/group-004842-ecbc9dbf6cb4_research.md`

## `sources/llvm-project/clang/lib/ASTMatchers/LowLevelHelpers.cpp`
- Purpose: small helper for pairing call/constructor arguments with parameter types.
- Important symbols:
  - `getCallee(const CXXConstructExpr&)`, `getCallee(const CallExpr&)`
  - `matchEachArgumentWithParamTypeImpl`
  - Public wrappers `matchEachArgumentWithParamType(const CallExpr&, ...)` and overload for `CXXConstructExpr`.
- Dependencies:
  - Uses Clang AST call/constructor/decl/type nodes and `llvm::function_ref`.
- Integration role:
  - Shared low-level utility likely consumed by matchers that need argument/parameter correlation.
  - Handles direct callees, function pointers, member function pointers, variadics, and overloaded member operators.
- Risks:
  - Explicitly skips the first argument of overloaded non-explicit-object member operator calls because it is the implicit object argument; that semantic exception is easy to miss.
  - If callee type info is incomplete or not a `FunctionProtoType`, helper falls back to `FunctionDecl` parameter types, otherwise silently skips unmatched args.
- Study notes:
  - This file is narrow but important for matchers like “argument with parameter type”; the core subtlety is accurate parameter recovery across call forms.
