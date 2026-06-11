# Research: sources/llvm-project/clang/lib/AST/ExprConstShared.h

Source group: `group-004831-300a45c6427b`
Grouped report: `Docs/researches/groups/group-004831-300a45c6427b_research.md`

## `sources/llvm-project/clang/lib/AST/ExprConstShared.h`
Shared header for constexpr-related helpers used by both Clang constant evaluators: the legacy `ExprConstant.cpp` path and the newer bytecode interpreter under `AST/ByteCode/`. It declares cross-engine utilities, not implementations.

Important symbols/configuration are the `GCCTypeClass` enum used for `__builtin_classify_type` compatibility, `EvaluateBuiltinClassifyType`, complex arithmetic helpers (`HandleComplexComplexMul/Div`), alignment evaluation (`GetAlignOfExpr`), GFNI bit-manipulation helpers (`GFNIMultiplicativeInverse`, `GFNIMul`, `GFNIAffine`), `NormalizeRotateAmount`, and floating min/max evaluation with optional rounding mode (`EvalScalarMinMaxFp`). Dependencies are intentionally minimal: forward declarations for AP integer/float classes and core AST types, plus `clang/Basic/TypeTraits.h`.

Integration role: it defines a narrow shared API so both constexpr evaluators implement the same semantics for builtin classification, arithmetic corner cases, alignment, and target-independent helper math. Risks are semantic coupling and compatibility sensitivity: changing `GCCTypeClass` numeric values or helper contracts can desynchronize evaluators or break GCC-compat behavior. Study notes: because this is only a declaration file, the main value is identifying the semantic surface area shared across constant-evaluation engines.
