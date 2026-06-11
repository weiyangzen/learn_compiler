# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprScalar.cpp

Source group: `group-004862-81206c82d46d`
Grouped report: `Docs/researches/groups/group-004862-81206c82d46d_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprScalar.cpp`

Purpose: scalar-expression lowering from Clang AST `Expr` nodes into CIR/MLIR values. `ScalarExprEmitter` is the main visitor, used by `CIRGenFunction::emitScalarExpr`, `emitPromotedScalarExpr`, `emitScalarConversion`, and compound-assignment helpers.

Important symbols/configuration:
- `BinOpInfo`: packages lowered operands, source range, AST/computation types, opcode, FP options, and original expr. Helper predicates (`isDivRemOp`, `mayHaveIntegerOverflow`, `isFixedPointOp`) drive overflow/special-case handling.
- `ScalarExprEmitter : StmtVisitor<..., mlir::Value>`: central dispatcher with many `Visit*` handlers for literals, casts, unary/binary ops, conditional operators, init lists, calls, lvalue loads, and C++/coroutine constructs.
- Conversion path:
  - `emitConversionToBool`, `emitScalarCast`, `emitScalarConversion`, `emitComplexToScalarConversion`.
  - `ScalarConversionOpts` threads sanitizer-related policy flags, but many checks still end in `errorNYI`.
- Arithmetic path:
  - `emitMul/Add/Sub/Div/Rem/Shl/Shr/And/Xor/Or`.
  - Signed overflow behavior is keyed off `LangOptions::getSignedOverflowBehavior()` and sanitizer flags.
  - Pointer arithmetic is split to `emitPointerArithmetic`, including VLA scaling and null-pointer-arithmetic extension handling.
- Control-flow lowering:
  - Logical `&&`/`||` use `cir::TernaryOp` for short-circuiting on scalars and elementwise compares on vectors.
  - `VisitAbstractConditionalOperator` selects between constant-fold elimination, vector ternary ops, plain `select`, or region-based `cir::TernaryOp`.
- Cast lowering:
  - `VisitCastExpr` covers many Clang `CastKind`s, including bitcasts, addrspace conversion, integer/pointer casts, base/derived conversions, member pointers, vector splats, and null casts.

Dependencies:
- Internal CIR codegen pieces: `CIRGenFunction`, `CIRGenConstantEmitter`, `CIRGenValue`, `CIRGenModule`, `CIRGenBuilderTy`.
- Clang AST/Sema-facing types: `Expr`, `BinaryOperator`, `UnaryOperator`, `QualType`, `ASTContext`, language/codegen/sanitizer options.
- CIR/MLIR dialect ops/types: `cir::ConstantOp`, `cir::CastOp`, `cir::Vec*` ops, `cir::TernaryOp`, `cir::PtrStrideOp`, `cir::PtrDiffOp`, `cir::Assorted arithmetic/logical ops`.

Integration role:
- This is the expression-side frontend for CIR lowering: statements and lvalues are delegated back into `CIRGenFunction`, while scalar rvalues are materialized here.
- It bridges Clang semantic distinctions into CIR-specific typing requirements, especially for bools, vectors, complex values, pointer arithmetic, and source-located operations.
- The file also exposes the public `CIRGenFunction` entry points at the bottom, making it part of the per-function lowering surface.

Risks:
- Large surface area is still NYI: many Objective-C paths, fixed-point operations, sanitizer instrumentation, matrix/scalable-vector support, some member-pointer and address-space cases, strict-vtable-pointer handling, OpenCL special cases, and several cleanup/cast edge cases.
- Overflow handling is intentionally incomplete: `mayHaveIntegerOverflow()` currently always returns true for constants, many sanitizer branches just report NYI, and some comments note divergence from classic LLVM codegen.
- Several conversions rely on later lowering passes for correctness/optimization, e.g. pointer-to-bool comments and same-size cast simplifications.
- Bool/int typing is delicate; the file already contains special repairs like `VisitMemberExpr` emitting `!cir.bool` instead of raw `i1`-style integer attrs.

Study notes:
- Read this together with classic `clang/lib/CodeGen/CGExprScalar.cpp`; many comments explicitly call out intentional divergence or future sharing points.
- The most important execution paths to trace are `emitScalarExpr -> Visit*`, `emitBinOps -> emit{Add/Sub/...}`, and `VisitCastExpr -> emitScalarConversion`.
- Short-circuit and ternary lowering are worth special attention because they mix cleanup scopes, region builders, and yield-type repair.
- Repeated `MissingFeatures`/`errorNYI` checks are a useful map of current CIR backend gaps.
