# Research: sources/llvm-project/clang/include/clang/AST/Stmt.h

Source group: `group-004774-f7e56e24cdc0`
Grouped report: `Docs/researches/groups/group-004774-f7e56e24cdc0_research.md`

## `sources/llvm-project/clang/include/clang/AST/Stmt.h`
- Purpose: primary AST statement/expression node interface and a large set of concrete statement node definitions. This file defines the storage model, traversal contract, allocation policy, and many core C/C++/GNU/MS/SEH/capture statements.
- Core architecture:
  - `Stmt` is the root, with `StmtClass` generated from `StmtNodes.inc`.
  - Allocation is forced through `ASTContext`; normal `new/delete` are blocked.
  - Node state is aggressively packed into a large union of bitfield structs keyed by `StmtClass`.
  - Traversal is standardized through `children()`, `StmtIterator`, and `llvm::iterator_range`.
- Important base APIs:
  - Introspection/printing: `getStmtClass`, `getStmtClassName`, `dump`, `printPretty`, `printJson`, `viewAST`.
  - identity/profiling: `getID`, `Profile`, `ProcessODRHash`.
  - source and control-flow helpers: `getSourceRange`, `IgnoreContainers`, `stripLabelLikeStatements`, likelihood helpers.
- Storage patterns worth tracking:
  - Many nodes use `llvm::TrailingObjects` to keep allocations compact and child layout contiguous (`CompoundStmt`, `CaseStmt`, `IfStmt`, `SwitchStmt`, `ReturnStmt`, `AttributedStmt`, etc.).
  - Several control-flow nodes store optional condition/init variables as synthesized `DeclStmt *` slots rather than raw `VarDecl *` only.
  - `children()` order is part of the ABI-like traversal contract and often drives how trailing storage is laid out.
- Concrete node families visible here:
  - Basic statements: `DeclStmt`, `NullStmt`, `CompoundStmt`, `LabelStmt`, `AttributedStmt`.
  - Control flow: `IfStmt`, `SwitchStmt`, `WhileStmt`, `DoStmt`, `ForStmt`, `GotoStmt`, `IndirectGotoStmt`, `ContinueStmt`, `BreakStmt`, `ReturnStmt`, `DeferStmt`.
  - Inline asm: `AsmStmt`, `GCCAsmStmt`, `MSAsmStmt`.
  - Windows SEH: `SEHExceptStmt`, `SEHFinallyStmt`, `SEHTryStmt`, `SEHLeaveStmt`.
  - Capture/outlining: `CapturedStmt` and nested `Capture`.
- Dependencies: broad AST and `clang/Basic` surface, plus LLVM ADTs, `Casting`, `TrailingObjects`, floating-point utilities, and source-location machinery.
- Integration role: this is one of the central AST ABI headers for the frontend. Parsing, sema, serialization, AST dumping, hashing, rewriting, and later codegen/analysis all depend on the node layouts and child traversal conventions defined here.
- Risks/invariants:
  - Bitfield packing is size-sensitive; the file has explicit `static_assert`s and many comments about not “trashing” adjacent fields.
  - Optional trailing storage must match the boolean flags exactly; many setters assert storage presence.
  - `children()` semantics differ subtly for special cases such as `if consteval`, which still stores a condition slot but skips it during traversal.
  - `reinterpret_cast<Stmt *>` / `reinterpret_cast<Expr *>` is pervasive; correctness depends on disciplined node-class use rather than type-safe storage.
- Study notes:
  - Start with `Stmt`, `DeclStmt`, `CompoundStmt`, `IfStmt`, and `SwitchStmt` to understand the general layout pattern.
  - Treat `children()` as the canonical cross-node traversal API; many LLVM utilities and visitors depend on it more than on field names.
