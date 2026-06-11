# Research: sources/llvm-project/clang/lib/Sema/SemaExprMember.cpp

Source group: `group-004969-83ade4abaad9`
Grouped report: `Docs/researches/groups/group-004969-83ade4abaad9_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaExprMember.cpp`

Purpose: semantic analysis for member-access expressions in Clang Sema. This file decides how `.` / `->` / implicit member references are interpreted across C++, Objective-C/Objective-C++, OpenCL vector swizzles, HLSL resource/matrix access, OpenMP-captured fields, and a few language-extension recovery paths.

Important symbols and configuration:
- `IMAKind` encodes implicit-member-access classification: definitely static, instance, mixed, dependent, unresolved, abstract/unevaluated allowances, and hard-error cases.
- `ClassifyImplicitMemberAccess`, `diagnoseInstanceReference`, `isPotentialImplicitMemberAccess`, `BuildPossibleImplicitMemberExpr`, `BuildImplicitMemberExpr` form the implicit-member pipeline.
- `BuildMemberReferenceExpr` is the main explicit/implicit member-access constructor. It handles lookup results, dependent cases, qualifier checks, overload/unresolved results, and per-decl AST construction.
- `LookupMemberExpr` is the large type-directed dispatcher for base expressions. It performs base conversions, normalizes `->`, handles record/ObjC/vector/HLSL cases, runs typo recovery, and emits recovery diagnostics.
- `BuildFieldReferenceExpr` computes value category/object kind/qualified member type propagation for fields, including reference fields, bit-fields, `mutable`, `NoDeref`, HLSL resource address-space stripping, and OpenMP privatization.
- `CheckExtVectorComponent`, `IsRGBA`, `IsValidOpenCLComponentSwizzleLength` validate ext-vector swizzles (`xyzw`, `rgba`, `s0123`, `hi/lo/even/odd`) and produce scalar/vector result types.
- Objective-C helpers `FindGetterSetterNameDecl*` support property syntax resolution on qualified `id`/protocol types.
- `CheckMemberAccessOfNoDeref` tracks dereference semantics for `noderef` analysis.
- Language/feature gates visible here: `CPlusPlus`, `CPlusPlus11`, `OpenCL`, `ObjC`, `ObjCAutoRefCount`, `ObjCWeak`, `HLSL`, `MicrosoftExt`, `OpenMP`, `DebuggerSupport`.

Dependencies:
- Heavy AST/Sema coupling: `DeclCXX/ObjC/Template`, `Expr*`, `TypeBase`, `Lookup`, `Overload`, `Scope`, `ScopeInfo`, plus `SemaHLSL`, `SemaObjC`, `SemaOpenMP`.
- Relies on many Sema services not defined here: name lookup, typo correction, dependent-expression builders, exception-spec resolution, diagnostics, OpenMP capture handling, HLSL conversions, ObjC property handling, and implicit conversion utilities.

Integration role:
- Sits on the critical path from parser actions such as `ActOnMemberAccessExpr` into fully-typed AST nodes: `MemberExpr`, `UnresolvedMemberExpr`, `CXXDependentScopeMemberExpr`, `ObjCIvarRefExpr`, `ObjCPropertyRefExpr`, `ExtVectorElementExpr`, `MatrixElementExpr`, `MSPropertyRefExpr`.
- Enforces standard rules like non-static member access context, qualified member/base compatibility, lvalue/glvalue requirements, and special constructor/destructor handler warnings.
- Also acts as recovery infrastructure: suggests `.` vs `->`, retries with overloaded arrow, retries after missing call parentheses, and supports ObjC builtin-type redefinition fallback.

Risks and sharp edges:
- `LookupMemberExpr` is very branch-heavy and language-multiplexed; regressions can easily affect unrelated frontends.
- Implicit-member classification is intentionally conservative in dependent contexts, so some diagnostics are deferred to instantiation.
- Value-category adjustments are subtle: CWG2813 discarded-value/glvalue conversions, bound-member typing, temporary materialization, array-member/no-deref handling.
- ObjC fallback/redefinition logic and visibility checks are interleaved with recovery; easy place for cascading diagnostics or accidental behavior changes.
- Vector swizzle rules differ by language mode, especially OpenCL length restrictions and rgba availability before OpenCL C 3.0.
- Field-type qualifier propagation is nuanced (`mutable`, `NoDeref`, address spaces, reference fields); changes here affect ABI-relevant type formation and downstream diagnostics.

Study notes:
- Read top-down as three layers: implicit-member classification, generic member-reference building, then specialized base-type dispatch.
- For C++ behavior, the key flow is `ActOnMemberAccessExpr` -> `BuildMemberReferenceExpr` -> `LookupMemberExpr` / `BuildFieldReferenceExpr` / `BuildMemberExpr`.
- For extension behavior, isolate per-language branches: ObjC object/property handling, OpenCL/HLSL vector or matrix access, OpenMP captured `this` field remapping.
- Good test targets from this file alone: static-vs-instance misuse, unrelated qualified members, overloaded/unresolved lookup, array member no-deref, vector swizzle legality, ObjC ivar/property diagnostics, HLSL constant-buffer/member conversion, and arrow/dot recovery.
