# Research: sources/llvm-project/clang/include/clang/AST/StmtOpenMP.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/include/clang/AST/StmtOpenMP.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/AST/StmtOpenMP.h/chunk-55e38aeac124-00001-of-00002_research.md` |
| 2 | 262144-265389 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/AST/StmtOpenMP.h/chunk-55e38aeac124-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-55e38aeac124-00001-of-00002`

## `sources/llvm-project/clang/include/clang/AST/StmtOpenMP.h`

**Purpose:** Defines Clang AST statement classes for OpenMP executable directives and loop transformation directives. This chunk covers the core directive base classes, canonical loop representation, many concrete OpenMP directives, and the storage/accessor patterns used for clauses, associated statements, helper expressions, and desugared loop-transformation results. The chunk ends mid-definition of `OMPErrorDirective`, so later declarations are not visible.

**Important symbols/configuration:**

- `OMPCanonicalLoop`: wraps a canonical `ForStmt` or `CXXForRangeStmt` associated with an OpenMP loop directive. Stores four children: syntactic loop, distance captured function, loop-variable captured function, and loop-variable reference. It bridges C/C++ loop semantics to logical OpenMP iteration counters used by `OpenMPIRBuilder`.
- `OMPExecutableDirective`: base for executable directives. Stores `OpenMPDirectiveKind`, source range, and trailing `OMPChildren` storage for clauses, associated statement, and directive-specific children. Provides clause filtering helpers, associated/captured statement access, structured block/raw statement access, and standalone detection.
- `used_clauses_child_iterator` and `specific_clause_iterator`: traversal utilities over clause children and clauses of a specific type.
- `OMPLoopBasedDirective`: base for loop-associated directives. Tracks `NumAssociatedLoops` and exposes helpers for walking canonical loop nests, including imperfectly nested loops and loop transformation callbacks.
- `OMPLoopDirective`: base for loop codegen directives such as `simd`, `for`, `parallel for`, `taskloop`, `distribute`, target/teams variants, and generic loop directives. Uses fixed child offsets plus per-loop arrays for counters, private counters, inits, updates, finals, dependent counters/inits, and final conditions.
- `HelperExprs` / `DistCombinedHelperExprs`: aggregate CodeGen helper expression bundles for collapsed loops, worksharing loops, distribute-combined constructs, and non-rectangular loop support.
- `OMPLoopTransformationDirective`: non-`Stmt` mixin-like base for loop transformations, tracking generated top-level loops and exposing transformed/desugared statements.
- Transformation directive classes visible here: `OMPTileDirective`, `OMPStripeDirective`, `OMPUnrollDirective`, `OMPReverseDirective`, `OMPInterchangeDirective`, `OMPFuseDirective`, `OMPSplitDirective`. They store `PreInits` and `TransformedStmt` children.
- Concrete executable directives include parallel, sections, section, scope, single, master, critical, task/taskyield/taskwait/taskgroup, flush, depobj, ordered, atomic, target/data/update/teams variants, cancellation/cancel, dispatch, masked, metadirective, generic loop, and many combined loop directives.
- Several directives carry extra state: `HasCancel`, `TaskReductionRefExpr`, cancellation region kind, `DirName` for `critical`, atomic expression flags, dispatch target-call location, metadirective `IfStmt`, and `CanBeParallelFor`.

**Dependencies:** Includes Clang AST and OpenMP-facing headers: `ASTContext`, `Expr`, `OpenMPClause`, `Stmt`, `StmtCXX`, `OpenMPKinds`, `SourceLocation`, plus LLVM casting utilities. The code relies heavily on `StmtClass`, `OpenMPDirectiveKind`, `OMPClause`, `OMPChildren`, `CapturedStmt`, `DeclRefExpr`, `ArrayRef`, `MutableArrayRef`, `SmallVector`, and LLVM `isa`/`cast`/`dyn_cast`.

**Integration role:** This header is the AST contract between OpenMP parsing/Sema, AST serialization (`ASTStmtReader`/`ASTStmtWriter` friends), AST traversal, and code generation. Directive instances are allocated in `ASTContext` with trailing `OMPChildren` storage, so construction APIs must size child storage exactly. Loop directives expose normalized helper expressions needed by CodeGen, while canonical loop and transformation nodes preserve the mapping from source loops to OpenMP logical iteration spaces and transformed loop nests.

**Risks:**

- Many accessors depend on hard-coded child offsets. Any added child must update allocation sizes, readers/writers, setters/getters, and offset calculations consistently.
- `cast<Expr>` and `cast<CapturedStmt>` assume non-null, correctly typed storage; malformed `CreateEmpty` deserialization or missed initialization will assert or crash.
- `numLoopChildren()` and `getArraysOffset()` are central to trailing storage layout. Incorrect directive-kind classification can corrupt child indexing.
- Several classes store extra children immediately after loop helper arrays for task reduction references; off-by-one errors are likely when modifying collapsed-loop storage.
- `OMPLoopTransformationDirective` is not itself a `Stmt`, so it stores a back-pointer `Stmt *S`; classof and transformed-stmt access rely on the concrete directive object remaining valid.
- Atomic directive semantics depend on compact bitfield flags and positional expression children; swapping `POS_*` order would affect codegen behavior.
- This is a partial chunk; declarations after `OMPErrorDirective` are unavailable, as are method definitions in corresponding `.cpp` files.

**Study notes:** Read this file as a storage-layout map, not just a list of directives. Most concrete directive classes are thin wrappers around `OMPExecutableDirective::createDirective()` patterns plus directive-specific child slots. For loop support, focus first on `OMPCanonicalLoop`, `OMPLoopBasedDirective`, `OMPLoopDirective::HelperExprs`, and the offset enum in `OMPLoopDirective`; those define how OpenMP loop semantics become AST children for later CodeGen. For transformations, compare the repeated `PreInitsOffset`/`TransformedStmtOffset` pattern across tile/stripe/unroll/reverse/interchange/fuse/split.

### Chunk 2: `chunk-55e38aeac124-00002-of-00002`

## `sources/llvm-project/clang/include/clang/AST/StmtOpenMP.h`

This chunk is the tail of Clang’s OpenMP AST statement/directive declarations. It defines creation and LLVM casting support for a few OpenMP directive AST node types.

Purpose:
- Declares factory APIs and RTTI hooks for OpenMP directive AST classes.
- Provides custom `llvm::CastInfo` specializations so `clang::Stmt *` can be safely cast to `OMPLoopTransformationDirective *` despite multiple inheritance.

Important symbols:
- `OMPErrorDirective`
  - Exposes `Create(...)` and `CreateEmpty(...)`.
  - Represents `#pragma omp error`.
  - Uses `classof` to identify `OMPErrorDirectiveClass`.
- `OMPAssumeDirective final : public OMPExecutableDirective`
  - Represents `#pragma omp assume`.
  - Comment notes it is not truly executable, but uses `OMPExecutableDirective` for convenience.
  - Constructors initialize the base with `OMPAssumeDirectiveClass` and `llvm::omp::OMPD_assume`.
  - `Create(...)` accepts clauses plus an associated `Stmt *AStmt`.
  - `CreateEmpty(...)` supports deserialization or placeholder construction.
  - `classof` checks for `OMPAssumeDirectiveClass`.
- `llvm::CastInfo<clang::OMPLoopTransformationDirective, clang::Stmt *>`
  - Overrides default LLVM casting behavior.
  - `isPossible` delegates to `OMPLoopTransformationDirective::classof(T)`.
  - `doCast` handles known concrete subclasses:
    - `OMPCanonicalLoopNestTransformationDirective`
    - `OMPCanonicalLoopSequenceTransformationDirective`
  - Uses `static_cast` from the concrete subclass to the multiple-inheritance base.
  - Calls `llvm_unreachable("unexpected type")` for impossible classof/cast mismatches.
- Const overload:
  - `CastInfo<..., const clang::Stmt *>` forwards through `ConstStrippingForwardingCast`.

Dependencies and integration:
- Depends on Clang AST infrastructure: `Stmt`, `ASTContext`, `SourceLocation`, `OMPClause`, `EmptyShell`, `ASTStmtReader`.
- Depends on LLVM support casting utilities: `CastInfo`, `dyn_cast`, `NullableValueCastFailed`, `DefaultDoCastIfPossible`, `ConstStrippingForwardingCast`, `llvm_unreachable`.
- Integrates OpenMP directive nodes into Clang’s statement hierarchy and LLVM-style RTTI/casting system.
- The custom `CastInfo` is ABI/layout relevant: it avoids unsafe C-style casts in a multiple-inheritance hierarchy.

Risks:
- `OMPLoopTransformationDirective::classof(T)` must stay aligned with the concrete subclasses handled in `doCast`; adding a new subclass without updating this specialization would hit `llvm_unreachable`.
- `OMPAssumeDirective` being modeled as an executable directive is explicitly a convenience choice; downstream code must not blindly assume all `OMPExecutableDirective` instances are semantically executable.
- Factory declarations imply allocation/layout behavior elsewhere; correctness depends on matching storage for clauses and associated statements in unavailable implementation.

Study notes:
- Pay attention to Clang’s pattern of private constructors plus static `Create`/`CreateEmpty` methods for AST nodes.
- `EmptyShell` constructors are commonly used by AST deserialization.
- This chunk shows why LLVM casting sometimes needs customization: multiple inheritance can make generic pointer casts incorrect unless routed through the exact concrete subclass.
