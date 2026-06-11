# Research: sources/llvm-project/clang/lib/CodeGen/CGExprCXX.cpp

Source group: `group-004878-08af248e3737`
Grouped report: `Docs/researches/groups/group-004878-08af248e3737_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGExprCXX.cpp`

- Purpose: C++-specific expression lowering for member calls, constructors/destructors, `new`/`delete`, RTTI (`typeid`), and `dynamic_cast`. This file is the main C++ ABI-facing expression bridge in Clang CodeGen.
- Important symbols:
  - `commonEmitCXXMemberOrOperatorCall`: shared argument assembly for implicit-object calls.
  - `EmitCXXMemberOrOperatorCall`, `EmitCXXDestructorCall`, `EmitCXXMemberCallExpr`, `EmitCXXMemberPointerCallExpr`: core member-call lowering, including virtual dispatch and member-function-pointer ABI handling.
  - `EmitCXXConstructExpr`: constructor emission entry point, handling zero-init, elision, base/delegating construction, and aggregate constructor loops.
  - `EmitCXXNewAllocSize`: computes allocation size, array cookie space, nested-array scaling, and overflow behavior for `new`.
  - `EmitNewArrayInitializer` / `EmitNewInitializer`: emit element initialization after allocation, including memset fast paths and partial-destruction cleanups.
  - `EnterNewDeleteCleanup` plus `CallDeleteDuringNew`: ensure allocation rollback if construction throws.
  - `EmitCXXDeleteExpr`, `EmitObjectDelete`, `EmitArrayDelete`, `EmitDestroyingObjectDelete`: lower all delete forms, including destroying delete and vector-deleting-destructor paths.
  - `EmitCXXTypeidExpr`, `EmitDynamicCast`: RTTI and dynamic cast lowering through ABI hooks and runtime null/type checks.
- Configuration and ABI-sensitive behavior:
  - Strongly driven by `CGCXXABI`, target hooks, `TargetInfo`, and `CodeGenOptions`.
  - Handles Apple Kext virtual-call peculiarities, CUDA kernel calls, strict vtable-pointer laundering, sanitizer type/null/alignment/vtable checks, SEH restrictions, aligned allocation, type-aware allocation/delete, and vector deleting destructors.
  - Honors C++ object model details: devirtualization, covariant-return avoidance, trivial special members, array cookies, placement new/delete, defaulted union members, and `ElideConstructors`.
- Dependencies and integration role:
  - Integrates with `CodeGenFunction`, `CodeGenModule`, runtime call arrangement (`CGFunctionInfo`), debug metadata, sanitizers, EH cleanup stack, and ABI-specific virtual/member-pointer helpers.
  - Sits between AST C++ semantics and lower-level aggregate/scalar emitters; for example, object construction eventually delegates into aggregate initialization or constructor-call helpers, while member call results may flow back into aggregate/complex/scalar paths.
- Risks / tricky areas:
  - Devirtualization logic is correctness-sensitive: it avoids covariant-return mismatches and missing derived-to-base `this` adjustments by falling back to virtual dispatch.
  - `new[]` size computation has several overflow conditions, signedness cases, cookie adjustments, and minimum-element checks from initializers.
  - Exception cleanup around `new` is delicate; placement delete arguments may need domination-preserving saves in conditional branches.
  - Delete lowering must coordinate destructor dispatch, destroying delete semantics, cookies, array length zero cases, and target-specific vector deleting destructor behavior.
  - RTTI/dynamic-cast paths rely on ABI null-check policies and exact-cast optimizations; mistakes here become runtime ABI bugs rather than local IR issues.
- Study notes:
  - Follow member-call flow from `EmitCXXMemberCallExpr` into `EmitCXXMemberOrOperatorMemberCallExpr`; that is where devirtualization, `this` adjustment, sanitizer checks, and final callee selection converge.
  - For allocation semantics, read `EmitCXXNewExpr` together with `EmitCXXNewAllocSize`, `EnterNewDeleteCleanup`, and `EmitNewArrayInitializer`.
  - For destruction, contrast single-object `EmitObjectDelete` with `EmitArrayDelete`.
  - Most “policy” decisions are delegated to `CGCXXABI`; this file mainly sequences evaluation, prepares arguments, and manages EH/sanitizer/control-flow scaffolding.
