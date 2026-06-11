# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprComplex.cpp

Source group: `group-004861-267f9ef07ec9`
Grouped report: `Docs/researches/groups/group-004861-267f9ef07ec9_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprComplex.cpp`
- Purpose: lowers complex-valued expressions into CIR using a dedicated `StmtVisitor`, including loads/stores, casts, unary/binary ops, assignments, conditionals, calls, and initialization forms.
- Important symbols:
  - `ComplexExprEmitter` is the core visitor.
  - `emitLoadOfLValue` / `emitStoreOfComplex` define complex memory semantics, including atomic-store fallback.
  - `emitComplexToComplexCast` and `emitScalarToComplexCast` map AST cast kinds to CIR cast kinds.
  - `emitBinAdd/Sub/Mul/Div` generate CIR complex ops or mixed scalar/complex decompositions.
  - `emitPromoted`, `emitPromotedComplexOperand`, `getPromotionType` manage excess-precision promotion/unpromotion.
  - `emitCompoundAssignLValue`, `emitCompoundAssign`, `emitBinAssignLValue` implement C/C++ assignment result rules and lvalue updates.
- Dependencies/configuration: uses `CIRGenBuilder`, `CIRGenFunction`, `CIRGenConstantEmitter`, AST `StmtVisitor`, CIR complex ops (`ComplexAddOp`, `ComplexMulOp`, `ComplexDivOp`, `ComplexCreate`, real/imag extractors), and FP options via `FPOptions` / `LangOptions::ComplexRangeKind`.
- Integration role: this file is the complex-expression specialization behind `CIRGenFunction::emitComplexExpr`, `emitComplexExprIntoLValue`, complex assignment helpers, and pre/post inc/dec support.
- Risks:
  - Large surface of NYI cases: ObjC nodes, pseudo objects, rewritten binary operators, many cast families, some atomic paths, OpenMP, `co_yield`.
  - Complex division assumes CIR op coverage for full complex/complex cases; scalar/complex special cases are only partially hand-expanded.
  - Promotion logic is nontrivial; scalar/complex mixed compound assignments are especially sensitive to correct element-type conversion ordering.
- Study notes:
  - Mixed scalar/complex add/sub/mul/div are lowered by extracting real/imag and rebuilding the complex result rather than forcing everything through a generic complex op.
  - Unary `+`/`-` and binary ops intentionally preserve excess precision during computation, then call `emitUnPromotedValue` afterward.
  - Conditional expressions use `cir::TernaryOp` plus `ConditionalEvaluation` scopes, so cleanup/dominance concerns are handled at the expression boundary.
