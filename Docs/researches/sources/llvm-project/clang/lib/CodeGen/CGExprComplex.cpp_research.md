# Research: sources/llvm-project/clang/lib/CodeGen/CGExprComplex.cpp

Source group: `group-004878-08af248e3737`
Grouped report: `Docs/researches/groups/group-004878-08af248e3737_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGExprComplex.cpp`

- Purpose: lowering for expressions of complex type. `ComplexExprEmitter` emits loads/stores, casts, arithmetic, compound assignments, conditionals, and calls for `_Complex`/C99 complex values as LLVM pairs of real/imaginary scalars.
- Important symbols:
  - `ComplexExprEmitter`: `StmtVisitor` producing `ComplexPairTy`.
  - `EmitLoadOfLValue` / `EmitStoreOfComplex`: canonical complex memory accessors, including atomic-complex load/store handling.
  - `EmitComplexToComplexCast` / `EmitScalarToComplexCast`: implement C complex conversion rules.
  - `EmitBinAdd`, `EmitBinSub`, `EmitBinMul`, `EmitBinDiv`: core arithmetic lowering.
  - `EmitRangeReductionDiv` and `EmitAlgebraicDiv`: two complex-division algorithms chosen by FP/complex-range settings.
  - `EmitComplexBinOpLibCall`: ABI-correct libcalls for hard complex multiply/divide cases.
  - `HigherPrecisionTypeForComplexArithmetic` / `getPromotionType`: excess-precision and `-fcomplex-arithmetic` / complex-range policy handling.
  - Entry points in `CodeGenFunction`: `EmitComplexExpr`, `EmitComplexExprIntoLValue`, `EmitStoreOfComplex`, `EmitLoadOfComplex`, and compound-assignment helpers.
- Configuration and floating-point behavior:
  - Sensitive to FP options and language options, especially complex range mode (`CX_Basic`, `CX_Improved`, `CX_Promoted`, `CX_Full`) and excess-precision promotion.
  - Uses promoted element types when safe, tracks `FPHasBeenPromoted`, and truncates results back with `EmitUnPromotedValue`.
  - Uses libcalls such as `__mulsc3` / `__divdc3` when exact IEEE/C11 Annex G semantics require more than inline algebra.
- Dependencies and integration role:
  - Builds on `CodeGenFunction`, `CodeGenModule`, `ConstantEmitter`, LLVM IRBuilder, and OpenMP runtime hooks.
  - Serves as the complex-valued counterpart to scalar and aggregate emitters; compound assignments and lvalue handling feed back into general `CodeGenFunction` assignment/update paths.
  - Reuses scalar conversion and atomic-lvalue infrastructure rather than reimplementing low-level storage rules.
- Risks / tricky areas:
  - Complex multiply/divide semantics are numerically delicate. The file intentionally mixes direct IR, range-reduction algorithms, and libcalls depending on fast-math / complex-range mode.
  - “Real operand masquerading in complex arithmetic” is encoded by `ComplexPairTy` with null imaginary parts in some paths; arithmetic helpers assume this carefully.
  - Promotion logic must preserve semantics while avoiding overflow in intermediates; `HigherPrecisionTypeForComplexArithmetic` is a key gate.
  - Volatile and atomic complex lvalues bypass some component-elision optimizations.
- Study notes:
  - Start with `EmitComplexExpr` and inspect `VisitCastExpr`, `VisitCallExpr`, arithmetic visitors, and assignment helpers.
  - For numerics, compare `EmitBinMul` and `EmitBinDiv`; they contain the main semantic choices.
  - `ComplexPairTy` is just a pair of scalar SSA values, so most behavior reduces to how/when those scalars are loaded, promoted, combined, and stored.
  - The file is narrowly focused: unlike aggregate/C++ emitters, it has little object-lifetime logic and is mostly about scalar-pair semantics plus ABI-correct libcall fallback.
