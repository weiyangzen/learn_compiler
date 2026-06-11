# Research: sources/llvm-project/clang/include/clang/AST/Expr.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/include/clang/AST/Expr.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/AST/Expr.h/chunk-49e05292d8f6-00001-of-00002_research.md` |
| 2 | 262144-290434 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/AST/Expr.h/chunk-49e05292d8f6-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-49e05292d8f6-00001-of-00002`

## `sources/llvm-project/clang/include/clang/AST/Expr.h`

Partial chunk: bytes 0-262144, ending mid-comment for `PseudoObjectExpr`.

**Purpose**

Defines Clang AST expression node interfaces and many concrete expression classes. `Expr` derives from `ValueStmt`, so expressions are also statements. This header is core AST surface for semantic analysis, constant evaluation, source-location tracking, serialization, import, CFG/codegen clients, and AST traversal.

**Important Symbols And Configuration**

- Include guard: `LLVM_CLANG_AST_EXPR_H`.
- Core base: `clang::Expr`
  - Stores expression type in `QualType TR`.
  - Stores dependence, value kind, and object kind in inherited stmt bitfields.
  - Enforces invariant that expression types are not reference types.
  - Provides classification APIs: lvalue/prvalue/xvalue/glvalue, modifiable lvalue, placeholder type checks, bit-field/vector/matrix/global-register references.
  - Provides constant-evaluation APIs: `EvaluateAsRValue`, `EvaluateAsInt`, `EvaluateAsFloat`, `EvaluateAsConstantExpr`, `isIntegerConstantExpr`, `isConstantInitializer`, object-size/string evaluation helpers.
  - Provides wrapper-skipping APIs: `IgnoreImpCasts`, `IgnoreCasts`, `IgnoreImplicit`, `IgnoreParens`, `IgnoreParenImpCasts`, `IgnoreParenNoopCasts`, etc.
- Expression dependence is explicit and constructor-driven via `setDependence(computeDependence(...))`; several setters warn or imply that dependence can become stale.
- `SubobjectAdjustment` records reference-binding lifetime-extension adjustments: derived-to-base, field, or member-pointer adjustment.
- `ConstantExpr` wraps an expression in a constant context and can tail-store no result, `uint64_t`, or `APValue`.
- Primary/value nodes visible here include `OpaqueValueExpr`, `DeclRefExpr`, `IntegerLiteral`, `FixedPointLiteral`, `CharacterLiteral`, `FloatingLiteral`, `ImaginaryLiteral`, `StringLiteral`, `PredefinedExpr`, `SourceLocExpr`, and `EmbedExpr`.
- Operator/call nodes include `ParenExpr`, `UnaryOperator`, `BinaryOperator`, `CompoundAssignOperator`, conditional operators, `ArraySubscriptExpr`, matrix subscripts, `CallExpr`, `MemberExpr`, casts, `OffsetOfExpr`, `UnaryExprOrTypeTraitExpr`, `ChooseExpr`, `GenericSelectionExpr`.
- Initializer nodes include `InitListExpr`, `DesignatedInitExpr`, `DesignatedInitUpdateExpr`, `NoInitExpr`, `ArrayInitLoopExpr`, `ArrayInitIndexExpr`, and `ImplicitValueInitExpr`.
- Extension/builtin nodes visible include OpenACC asterisk size, SYCL unique stable name, GNU `__null`, GNU statement expression, GNU address-of-label, vector/matrix element access, OpenCL `__builtin_astype`, `__builtin_convertvector`, `__builtin_shufflevector`, `__builtin_va_arg`, `#embed`, and predefined/source-location builtins.

**Dependencies**

- Clang AST/basic dependencies: `APNumericStorage`, `APValue`, `ASTVector`, `ComputeDependence`, `Decl`, `DeclAccessPair`, `DependenceFlags`, `OperationKinds`, `Stmt`, `TemplateBase`, `TypeBase`, `CharInfo`, `LangOptions`, `SyncScope`, `TypeTraits`.
- LLVM dependencies: `APFloat`, `APSInt`, `SmallVector`, `StringRef`, iterators, `AtomicOrdering`, `Compiler`, `TrailingObjects`.
- Heavy use of `ASTContext`, `QualType`, `SourceLocation`, `SourceRange`, `TypeSourceInfo`, `Decl` subclasses, `FPOptionsOverride`, and `llvm::TrailingObjects`.

**Integration Role**

This header defines the in-memory representation and public API for many Clang expression AST nodes. Sema creates these nodes through `Create` factories, AST readers/writers deserialize through `CreateEmpty` and friend access, AST importers may mutate fields directly, and analysis/codegen clients inspect children, source locations, value categories, casts, constant-folded values, and callee/member declarations.

Several classes optimize AST memory layout with trailing storage: `DeclRefExpr`, `ConstantExpr`, `StringLiteral`, `UnaryOperator`, `OffsetOfExpr`, `CallExpr`, `MemberExpr`, casts, `ParenListExpr`, `DesignatedInitExpr`, `GenericSelectionExpr`, and vector conversion nodes. This matters for ABI/binary tooling that inspects AST layouts or serialized AST data.

**Risks And Invariants**

- `Expr::setType` asserts expressions cannot have reference type; callers must encode reference results through value kind.
- Many mutators do not recompute dependence automatically. `CallExpr::setArg` explicitly leaves dependence stale unless the caller recomputes.
- Trailing-object layouts are fragile. `CallExpr` manually fixes trailing storage at byte offset 32 and assumes subclasses are 32 bytes or smaller.
- Pointer tagging appears in `OffsetOfNode`, `CompoundLiteralExpr`, `VAArgExpr`, `BlockVarCopyInit`, `InitListExpr`, and designator storage; alignment assumptions are critical.
- `StringLiteral::getString()` asserts unevaluated or one-byte character width; wide/UTF16/UTF32 users must use byte/code-unit APIs.
- `EmbedExpr` exposes embedded bytes through a fake `IntegerLiteral` child reused during iteration; clients must not treat yielded node identity as stable per element.
- `MatrixSubscriptExpr::getColumnIdx() const` asserts the expression is complete; incomplete matrix index nodes exist during initial AST construction.
- `InitListExpr::children()` omits the array filler expression per visible FIXME.
- `CastExpr::changesVolatileQualification()` is explicitly about this cast node only, not a whole conversion sequence.
- Several classes expose serialization/import-only setters and friends; preserving bitfields, source locations, and trailing storage is necessary when modifying ASTs.

**Study Notes**

Read this file as an AST contract more than an implementation body. Focus on constructor invariants, `classof` ranges, child iteration, source-location APIs, and factory allocation patterns. For downstream work, track which nodes preserve syntactic form versus semantic form: examples include `InitListExpr`, `ExplicitCastExpr`, `GenericSelectionExpr`, `PseudoObjectExpr` comment, and wrapper-skipping APIs on `Expr`.

The most ABI/tooling-relevant areas in this chunk are `CallExpr` manual layout, `TrailingObjects` usage, AST reader/writer friend access, `VAArgExpr::isMicrosoftABI`, string literal byte/code-unit storage, `#embed` binary literal handling, and constant-expression result storage.

### Chunk 2: `chunk-49e05292d8f6-00002-of-00002`

## `sources/llvm-project/clang/include/clang/AST/Expr.h`

Partial view covering several Clang AST `Expr` node classes near the end of the header.

**Purpose:** Defines expression AST nodes for pseudo-object modeling, atomic builtins, OpenMP/OpenACC array sections, HLSL out/inout arguments, semantic recovery expressions, and diagnostic streaming support.

**Important symbols:**

- `PseudoObjectExpr`: represents expressions with a syntactic form plus one or more semantic forms. Uses `llvm::TrailingObjects<PseudoObjectExpr, Expr *>`.
  - First trailing expression is always the syntactic form.
  - Semantic expressions start at index 1.
  - `ResultIndex == 0` means no semantic result; otherwise it is stored one higher than the semantic index.
  - Exposes `semantics_begin/end`, `semantics()`, `getSemanticExpr()`, `getResultExpr()`, and child iteration over all subexpressions.

- `AtomicExpr`: represents variadic Clang atomic builtins including GNU `__atomic_*`, C11 `__c11_atomic_*`, OpenCL, HIP, and scoped atomics.
  - `AtomicOp` enum is generated from `clang/Basic/Builtins.inc`.
  - Stores operands in fixed slots such as `PTR`, `ORDER`, `VAL1`, `ORDER_FAIL`, `VAL2`, `WEAK`, with optional scope at `NumSubExprs - 1`.
  - Key helpers: `getNumSubExprs(AtomicOp)`, `getValueType()`, `getOpAsString()`, `isCmpXChg()`, `hasVal1Operand()`, `isOpenCL()`, `isHIP()`, `isVolatile()`.
  - `getScopeModel()` maps OpenCL, HIP, scoped, and non-scoped atomics to `AtomicScopeModelKind`.

- `ArraySectionExpr`: represents both OpenMP array sections and OpenACC subarrays.
  - Differentiated by `ArraySectionType { OMPArraySection, OpenACCArraySection }`.
  - OMP form supports `Base`, `LowerBound`, `Length`, and `Stride`.
  - OpenACC form supports `Base`, `LowerBound`, and `Length`; stride access asserts.
  - Tracks colon and right-bracket locations.
  - Provides type helpers `getBaseOriginalType()`, `getElementType()`, and `getBaseType()`.

- `HLSLOutArgExpr`: represents HLSL `out` and `inout` argument temporaries.
  - Contains three subexpressions: base lvalue `OpaqueValueExpr`, casted temporary `OpaqueValueExpr`, and writeback cast expression.
  - `isInOut()` distinguishes `inout` from `out`.
  - The node is always an lvalue and asserts that its type is not dependent.

- `RecoveryExpr`: preserves malformed source expressions after semantic errors.
  - Uses trailing `Expr *` storage for captured subexpressions.
  - Records source begin/end locations.
  - Exists to keep broken expressions in the AST and allow `Expr::containsErrors()`-style suppression of follow-on diagnostics.
  - May preserve a known type even when construction of the intended AST node failed.

- `operator<<(StreamingDiagnostic, const Expr *)`: inserts an `Expr *` into diagnostics by tagging the pointer as `DiagnosticsEngine::ak_expr`.

**Dependencies and configuration:**

- Depends heavily on Clang AST infrastructure: `Expr`, `Stmt`, `ASTContext`, `QualType`, `SourceLocation`, `ExprValueKind`, `ExprObjectKind`, `OpaqueValueExpr`, `EmptyShell`, `ASTStmtReader`, and `ASTStmtWriter`.
- Uses LLVM support types and utilities: `ArrayRef`, `StringRef`, `TrailingObjects`, `cast`, `cast_or_null`, `llvm_unreachable`, and `LLVM_READONLY`.
- Atomic operation definitions are externally generated through `clang/Basic/Builtins.inc`.
- Atomic scope behavior depends on `AtomicScopeModel` and `AtomicScopeModelKind`.

**Integration role:**

- These classes are part of Clang’s serialized and traversable AST expression model.
- `friend class ASTStmtReader` / `ASTStmtWriter` indicates direct participation in AST deserialization/serialization.
- `children()` implementations expose subexpressions to generic AST traversal, visitors, matchers, diagnostics, and tooling.
- Source-location accessors integrate these nodes with diagnostics, source ranges, and AST consumers.
- `classof()` methods support LLVM-style RTTI for `Stmt`/`Expr` dynamic dispatch.

**Risks and sharp edges:**

- `PseudoObjectExpr::ResultIndex` uses a non-obvious off-by-one encoding, and comments note `ASTStmtWriter` assumes it.
- Several accessors rely on assertions rather than graceful failure, especially `AtomicExpr::getScope()`, operand-specific atomic getters, and OpenACC stride accessors.
- `AtomicExpr` operand layout varies by operation; incorrect `Op`/`NumSubExprs` combinations can make getters read the wrong slot.
- `getScopeModel()` depends on enum range ordering from generated builtin IDs; the FIXME explicitly notes grouping limitations.
- `ArraySectionExpr::children()` changes its endpoint based on `ASType`; mistakes here could omit or expose invalid subexpressions.
- `RecoveryExpr` intentionally creates dependent/error-containing AST nodes outside normal template-dependent contexts, which consumers must handle carefully.

**Study notes:**

- Treat these as AST data-layout definitions, not semantic implementations; many validation rules are enforced elsewhere.
- For tooling, prefer public accessors over interpreting `SubExprs` layout directly.
- For serialization work, preserve bit encodings and child ordering exactly.
- For atomic analysis, always branch on `getOp()` before assuming operand positions.
- For OpenMP/OpenACC array sections, check `isOMPArraySection()` or `isOpenACCArraySection()` before requesting stride or second-colon information.
