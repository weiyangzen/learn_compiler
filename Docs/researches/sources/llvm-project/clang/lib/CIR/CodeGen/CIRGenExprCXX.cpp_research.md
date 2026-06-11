# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprCXX.cpp

Source group: `group-004861-267f9ef07ec9`
Grouped report: `Docs/researches/groups/group-004861-267f9ef07ec9_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenExprCXX.cpp`
- Purpose: lowers C++-specific expression semantics from Clang AST into CIR/MLIR, covering member/operator calls, constructors/destructors, `new`/`delete`, dynamic casts, RTTI/typeid, CUDA kernel calls, and array initialization.
- Important symbols:
  - `commonBuildCXXMemberOrOperatorCall` centralizes `this`/implicit-arg setup and call argument ordering.
  - `emitCXXMemberPointerCallExpr`, `emitCXXMemberOrOperatorMemberCallExpr`, `emitCXXMemberOrOperatorCall` handle direct, virtual, and member-pointer dispatch.
  - `emitCXXConstructExpr`, `emitNullBaseClassInitialization`, `emitNewArrayInitializer`, `emitNewInitializer` implement construction and array element initialization paths.
  - `emitCXXNewAllocSize`, `calculateCookiePadding`, `enterNewDeleteCleanup`, `CallDeleteDuringNew` implement allocation sizing, cookie handling, and EH cleanup for failed initialization.
  - `emitCXXDeleteExpr`, `emitDeleteCall`, `emitObjectDelete`, `emitDestroyingObjectDelete` cover delete semantics.
  - `emitDynamicCast`, `emitCXXTypeidExpr`, `emitCXXTypeidFromVTable` route RTTI-dependent operations through the ABI layer.
- Dependencies/configuration: heavily depends on `CIRGenCXXABI`, `CIRGenFunction`, `CIRGenConstantEmitter`, Clang C++ AST nodes, CIR dialect ops/builders, and `LangOpts`/target info (`CUDAIsDevice`, `HIP`, `AppleKext`, `StrictVTablePointers`, constructor elision, aligned allocation).
- Integration role: this is the main C++ expression lowering bridge between semantic AST and CIR runtime/ABI hooks. Virtual dispatch, destructor routing, array cookies, RTTI, and CUDA runtime integration are delegated outward, but the sequencing/evaluation rules live here.
- Risks:
  - Many explicit `errorNYI` / `MissingFeatures` guardrails: sanitizers, MS ABI, AppleKext, type-aware allocation, vector deleting dtors, strict vtable pointers, several array-init cases, Objective-C lifetime paths.
  - Devirtualization is intentionally conservative; covariant returns and unsupported derived-to-base `this` adjustments fall back to virtual dispatch.
  - `new[]` sizing and overflow logic is subtle; dynamic paths rely on overflow ops plus all-ones fallback to force allocator failure.
  - EH cleanup for `new` is complex and bifurcates on conditional-branch context, using temporary allocas to preserve dominance.
- Study notes:
  - Assignment operators honor C++17 RHS-before-LHS evaluation by pre-emitting right-to-left args into `rtlArgStorage`.
  - Array initialization has several optimized fast paths: string-literal copy, memset-based zero init, trivial constructor short-circuiting.
  - Result-pointer handling in `emitCXXNewExpr` is carefully staged so cookie-adjusted pointers survive cleanup scopes and null-check regions.
