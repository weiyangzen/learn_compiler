# Research: sources/llvm-project/clang/lib/CodeGen/CGExprScalar.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/CodeGen/CGExprScalar.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGExprScalar.cpp/chunk-7b29ae007f97-00001-of-00002_research.md` |
| 2 | 262144-266378 | `Docs/researches/chunks/sources/llvm-project/clang/lib/CodeGen/CGExprScalar.cpp/chunk-7b29ae007f97-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7b29ae007f97-00001-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGExprScalar.cpp`

**Purpose:** Implements Clang CodeGen lowering for scalar-valued AST expressions into LLVM IR. The central `ScalarExprEmitter` is a `StmtVisitor` that handles literals, casts, unary/binary operators, scalar loads, vector/matrix scalar forms, pointer arithmetic, sanitizer instrumentation, atomic scalar updates, ObjC/C++ special cases, and HLSL/OpenCL extensions.

**Important symbols/configuration:**  
`BinOpInfo` carries lowered operands, computation type, opcode, FP options, and source expression for binary/unary-as-binary operations. `mayHaveIntegerOverflow`, `CanElideOverflowCheck`, and `getOverflowBehaviorConsideringType` drive overflow behavior using `LangOptions`, sanitizer settings, and `OverflowBehaviorType` annotations. `ScalarConversionOpts` controls implicit integer truncation/sign-change checks. Major methods include `EmitScalarConversion`, `EmitScalarCast`, `EmitFloatConversionCheck`, `EmitIntegerTruncationCheck`, `EmitIntegerSignChangeCheck`, `EmitOverflowCheckedBinOp`, `EmitFixedPointBinOp`, `EmitScalarPrePostIncDec`, `EmitCompoundAssignLValue`, `EmitCompare`, `EmitPointerArithmetic`, and `EmitCheckedInBoundsGEP` shown only partially.

**Dependencies:** Heavy integration with Clang CodeGen internals: `CodeGenFunction`, `CodeGenModule`, `CGBuilderTy`, ABI helpers, ARC/ObjC runtime, OpenMP runtime, HLSL runtime, sanitizer machinery, debug info, record layout, and target info. LLVM dependencies include `IRBuilder`-style instruction creation, `MatrixBuilder`, `FixedPointBuilder`, overflow intrinsics, PowerPC/AltiVec intrinsics, constrained FP intrinsics, GEP type iteration, `DataLayout`, `APInt`, and `APFloat`.

**Integration role:** This file is a core CodeGen bridge from semantic AST expression forms to IR. Public entry points at the end wire it into `CodeGenFunction`: `EmitScalarExpr`, `EmitScalarConversion`, `EmitComplexToScalarConversion`, `EmitPromotedScalarExpr`, `EmitScalarPrePostIncDec`, `EmitObjCIsaExpr`, `EmitCompoundAssignmentLValue`, and pointer-overflow-aware `EmitCheckedInBoundsGEP`. Other CodeGen components call these when a scalar rvalue or scalar conversion is needed.

**Risks:** Semantics are highly configuration-sensitive. Overflow behavior depends on signedness, sanitizer flags, language mode, promoted integer width, and `OverflowBehaviorType`. Pointer arithmetic must preserve C/C++ UB rules while tolerating known GNU/glibc idioms. Cast lowering must account for address spaces, pointer authentication, invariant groups, scalable/fixed vector ABI details, half storage types, CFI, ARC, and member pointers. Sanitizer checks intentionally avoid some widened/promoted cases, so changes can silently alter diagnostics or IR poison/UB assumptions. Atomic inc/dec and compound assignment use both fast `atomicrmw` paths and compare-exchange loops.

**Study notes:** Start with `ScalarExprEmitter`’s visitor methods, then trace shared helpers for conversions and binary ops. The most important control points are `EmitScalarConversion` for type changes, `EmitAdd/Sub/Mul/Div/Rem/Shl/Shr` for arithmetic semantics, `EmitOverflowCheckedBinOp` for checked arithmetic, and `CodeGenFunction::EmitPointerArithmetic` for pointer math. The chunk ends mid-`EmitCheckedInBoundsGEP`, so pointer-overflow check completion is not visible here.

### Chunk 2: `chunk-7b29ae007f97-00002-of-00002`

## `sources/llvm-project/clang/lib/CodeGen/CGExprScalar.cpp` (chunk)

This chunk implements sanitizer-aware emission for in-bounds GEPs in Clang CodeGen. Its main purpose is to compute a pointer result plus runtime validity checks for `-fsanitize=pointer-overflow`, while falling back to ordinary `CreateGEP(..., inBounds)` when that sanitizer is disabled.

Important symbols and behavior visible here:
- `CodeGenFunction::EmitCheckedInBoundsGEP(...)` exists in two layers:
  - A lower-level form operating on raw pointer values and emitting checks before returning `GEPVal`.
  - An `Address`-based wrapper that either emits a plain GEP or routes through the checked form, then rewraps with `RawAddress(...)`.
- `SanOpts.has(SanitizerKind::PointerOverflow)` gates all extra checking.
- `PerformNullCheck` and `PerformOverflowCheck` decide which dynamic conditions are collected into `Checks`.
- `EvaluatedGEP.TotalOffset` and `EvaluatedGEP.OffsetOverflows` are central precomputed inputs; this code trusts earlier offset evaluation and only validates the final pointer arithmetic result.
- `SignedIndices` and `IsSubtraction` select the comparison strategy:
  - signed offset: compare computed/base ordering based on offset sign
  - unsigned addition: result must be `>=` base
  - unsigned subtraction: result must be `<=` base
- `llvm::GEPNoWrapFlags::inBounds()` is always used in the non-sanitized fast path, with `noUnsignedWrap()` added only for unsigned non-subtraction cases.

Dependencies visible in the chunk:
- LLVM IRBuilder operations such as `CreatePtrToInt`, `CreateAdd`, `CreateICmp*`, `CreateSelect`, `CreateAnd`, `CreateNot`.
- LLVM integer/pointer types via `IntPtrTy`, `llvm::ConstantInt::getNullValue`.
- Clang sanitizer plumbing via `SanitizerKind::PointerOverflow`, `EmitCheck`, `EmitCheckSourceLocation`, and `CheckHandler`.
- Clang address abstraction via `Address`, `RawAddress`, and `Addr.emitRawPointer(*this)`.

Integration role:
- This sits at the boundary between Clang AST/semantic intent (“inbounds GEP”) and LLVM IR generation.
- It ensures sanitizer-instrumented builds preserve source-level provenance checks without poisoning the emitted runtime arguments: the runtime receives `IntPtr` and `ComputedGEP`, not the possibly poisoned `GEPVal`.
- The wrapper preserves alignment and element-type metadata when rebuilding an `Address`.

Risks and edge cases visible here:
- Correctness depends on `EvaluatedGEP.TotalOffset` and `OffsetOverflows` being computed consistently with the eventual GEP semantics; any mismatch would invalidate the runtime check logic.
- The signed-index path is subtle: it mixes unsigned base-pointer comparison with signed offset sign tests, which is easy to misunderstand or regress.
- Null handling is intentionally strict: null base requires null result and vice versa. That matches the inbounds rule described in comments, but it is a delicate semantic contract.
- The early return for zero total offset avoids checks entirely; that is efficient, but worth remembering when tracing why some inbounds GEPs are not instrumented.

Study notes:
- Read this as “reconstruct GEP legality from integer pointer arithmetic,” not as ordinary address computation.
- The comments are part of the implementation contract; they explain why each comparison proves absence of wrap.
- The `Address` overload is the easier entry point for call-site analysis; the raw-pointer overload is where the actual sanitizer logic lives.
