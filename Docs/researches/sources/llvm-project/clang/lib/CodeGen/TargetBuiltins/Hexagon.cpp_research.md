# Research: sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/Hexagon.cpp

Source group: `group-004894-4e11d74efa31`
Grouped report: `Docs/researches/groups/group-004894-4e11d74efa31_research.md`

## `sources/llvm-project/clang/lib/CodeGen/TargetBuiltins/Hexagon.cpp`
- Purpose: lowers Hexagon builtins, especially cases where Clang builtin signatures do not match LLVM intrinsic signatures directly.
- Important symbols: `getIntrinsicForHexagonNonClangBuiltin` builds a sorted builtin-to-intrinsic table, including `BuiltinsHexagonMapCustomDep.def`; `EmitHexagonBuiltinExpr` handles predicate tuple returns, masked-store legacy forms, circular addressing (`MakeCircOp`), and bit-reverse loads (`MakeBrevLd`).
- Dependencies: `llvm/IR/IntrinsicsHexagon.h`, Clang builtin enums, `CGM.getIntrinsic`, `EmitPointerWithAlignment`, and Hexagon-specific vector predicate conversions through `V2Q`/`Q2V`.
- Integration role: adapts frontend calling conventions to backend intrinsic conventions, especially for builtins that update base pointers or predicates through pointer arguments rather than return values.
- Risks: evaluation-order-sensitive expressions are called out explicitly in `MakeBrevLd`; code relies on correct alignment and pointer element typing, and legacy masked-store handling strips only a specific `CK_BitCast` implicit cast shape.
- Study notes: the tuple-return handling is the key pattern here: LLVM intrinsics may return `{value, predicate}` or `{value, new_base}`, while C builtins express the extra result through pointer arguments and stores.
