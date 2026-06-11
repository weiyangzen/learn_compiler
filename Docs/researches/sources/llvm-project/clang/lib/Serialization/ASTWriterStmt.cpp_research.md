# Research: sources/llvm-project/clang/lib/Serialization/ASTWriterStmt.cpp

Source group: `group-004988-58408283a5ee`
Grouped report: `Docs/researches/groups/group-004988-58408283a5ee_research.md`

## `sources/llvm-project/clang/lib/Serialization/ASTWriterStmt.cpp`
Purpose: statement/expression serializer for Clang AST. It emits `Stmt`/`Expr` records, chooses compact abbrevs for common nodes, and manages substatement emission order for lazy AST reconstruction.

Important symbols/configuration:
- `ASTStmtWriter : StmtVisitor<...>` is the main encoder, mirroring the decl writer.
- `PakedBitsWriter` packs bits across layered `Visit*` calls so base/derived writers can share one packed slot; this is central to expr/call/cast/decl-ref encodings.
- `VisitExpr` writes common expression metadata first: dependence, value kind, object kind, then type.
- Abbrev hot paths:
  - `DeclRefExpr`, `IntegerLiteral`, `CharacterLiteral`, `ImplicitCastExpr`, `BinaryOperator`, `CompoundAssignOperator`, `CallExpr`, `CXXOperatorCallExpr`, `CXXMemberCallExpr`, `CompoundStmt`.
- Statement emission/runtime support:
  - `ASTWriter::WriteSubStmt` deduplicates repeated subtrees with `STMT_REF_PTR`, detects cycles in debug builds, and records per-subtree bitstream offsets.
  - `ASTRecordWriter::FlushStmts` emits queued statements separated by `STMT_STOP`.
  - `FlushSubStmts` emits nested substatements in reverse order for reader stack discipline.
- Local serializer helpers:
  - `AddTemplateKWAndArgsInfo`
  - `addConstraintSatisfaction`
  - `addSubstitutionDiagnostic`

Dependencies:
- Clang AST stmt/expr classes across core C/C++, ObjC, coroutines, CUDA, OpenMP, OpenACC, HLSL, SYCL, Microsoft extensions.
- `ASTRecordWriter` for cross-object encoding of decl refs, type refs, source locations, AP values, template args, clauses, etc.
- `ASTWriter` switch-case ID table for `SwitchStmt`/`SwitchCase` serialization.

Integration role:
- This is the payload backend used whenever decl serialization calls `Record.AddStmt(...)`.
- It must stay in lockstep with `ASTReaderStmt.cpp`, including special emission order and `STMT_STOP` framing.
- Shares abbrevs defined in `ASTWriterDecl.cpp`’s `WriteDeclAbbrevs()`.

Risks:
- Encoding is highly positional; `PakedBitsWriter` makes small refactors dangerous because later fields may rely on an earlier reserved slot.
- `WriteSubStmt` memoization means shared subtrees serialize as references; reader assumptions about identity matter.
- `VisitCXXReflectExpr` is an explicit `assert(false)` placeholder, so reflection AST serialization is not implemented in this snapshot.
- Several handlers intentionally collapse forms onto shared codes (`Matrix*SubscriptExpr` use `EXPR_ARRAY_SUBSCRIPT`), so reader-side disambiguation must remain exact.
- Visible typo risk: `VisitOMPStripeDirective` sets `serialization::STMP_OMP_STRIPE_DIRECTIVE`; if that is not an intentional enum spelling, it is a brittle compile-time or protocol mismatch point.

Study notes:
- Best reading path: `VisitExpr` -> common expression families (`VisitCallExpr`, `VisitCastExpr`, `VisitBinaryOperator`) -> feature-specific nodes.
- Pay close attention to when counts/flags are emitted before variable-length trailing data; those choices are driven by reader allocation needs.
- `FlushStmts` vs `FlushSubStmts` explains why stmt serialization order is not simple preorder.
