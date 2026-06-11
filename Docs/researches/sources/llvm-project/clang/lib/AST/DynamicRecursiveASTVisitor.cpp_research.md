# Research: sources/llvm-project/clang/lib/AST/DynamicRecursiveASTVisitor.cpp

Source group: `group-004830-6547b1a39f6a`
Grouped report: `Docs/researches/groups/group-004830-6547b1a39f6a_research.md`

## `sources/llvm-project/clang/lib/AST/DynamicRecursiveASTVisitor.cpp`
Purpose: implements `DynamicRecursiveASTVisitorBase<Const>` as a virtual, non-CRTP facade over `RecursiveASTVisitor`, while keeping `RecursiveASTVisitor` out of the public header to avoid template-instantiation and parse-cost leakage.

Important symbols/configuration:
- `Impl<Const>` is the core bridge: it inherits `RecursiveASTVisitor<Impl<Const>>`, stores `DynamicRecursiveASTVisitorBase<Const> &Visitor`, and forwards every DRAV-overridable hook back into virtual calls on `Visitor`.
- Traversal policy comes from mutable flags on `Visitor`: `ShouldVisitTemplateInstantiations`, `ShouldWalkTypesOfTypeLocs`, `ShouldVisitImplicitCode`, `ShouldVisitLambdaBody`.
- `shouldTraversePostOrder()` is hardcoded `false`; this file explicitly declines post-order support.
- `FORWARD_TO_BASE` / `FORWARD_TO_BASE_EXACT` generate default DRAV implementations that construct `Impl<Const>` and call the corresponding qualified `RecursiveASTVisitor` base implementation.
- Macro expansion over `DeclNodes.inc`, `StmtNodes.inc`, `TypeNodes.inc`, and `TypeLocNodes.def` mass-generates `Traverse*`, `Visit*`, and `WalkUpFrom*` forwarding.
- Explicit template instantiations at the end emit both `DynamicRecursiveASTVisitorBase<false>` and `<true>`.

Dependencies:
- Directly depends on `clang/AST/DynamicRecursiveASTVisitor.h` and `clang/AST/RecursiveASTVisitor.h`.
- ABI/interface coverage depends on Clang node-list `.inc`/`.def` files; adding new AST node kinds requires these macro-generated forwarders to remain aligned.

Integration role:
- This is the runtime-polymorphic adapter layer for AST traversals in Clang when callers want overrideable visitor methods without CRTP at the API boundary.
- Default behavior intentionally mirrors an uncustomized `RecursiveASTVisitor`, but overridden DRAV methods still intercept recursive calls made deep inside RAV.

Risks:
- New virtual hooks added to `DynamicRecursiveASTVisitorBase` must also be forwarded through `Impl`; otherwise derived overrides silently stop participating in recursive traversal.
- `const_cast` in forwarding macros is deliberate because RAV APIs are mostly non-const; correctness depends on visitors not mutating through logically-const traversals in invalid ways.
- Post-order traversal is unsupported; code expecting `RecursiveASTVisitor` post-order semantics will diverge here.

Study notes:
- Read `Impl` and the `FORWARD_TO_BASE` macros together; that is the whole dispatch trick.
- The file-level comment is unusually important: it explains why repeated tiny `Impl` constructions are acceptable and how virtual dispatch re-enters DRAV from CRTP code.
