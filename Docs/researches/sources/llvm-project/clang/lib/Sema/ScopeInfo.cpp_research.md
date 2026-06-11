# Research: sources/llvm-project/clang/lib/Sema/ScopeInfo.cpp

Source group: `group-004962-3c36e73913d4`
Grouped report: `Docs/researches/groups/group-004962-3c36e73913d4_research.md`

## `sources/llvm-project/clang/lib/Sema/ScopeInfo.cpp`

- Purpose: implements `FunctionScopeInfo` and related semantic-context helpers that accumulate per-function/block/lambda analysis state during Sema.
- `FunctionScopeInfo::Clear()` is the reset point for a large amount of per-body state:
  - control-flow markers (`HasBranchProtectedScope`, `HasIndirectGoto`, `HasFallthroughStmt`, etc.),
  - ObjC initializer/super-call diagnostics state,
  - first-location tracking for returns/tries/VLAs/coroutines,
  - coroutine bookkeeping (`CoroutinePromise`, suspend pointers, parameter moves),
  - collections such as `SwitchStack`, `Returns`, `WeakObjectUses`, `Blocks`, `ByrefBlockVars`, `AddrLabels`.
- Weak-reference tracking:
  - `WeakObjectProfileTy::getBaseInfo` canonicalizes a base object from several AST forms (`DeclRefExpr`, `MemberExpr`, `ObjCIvarRefExpr`, `PseudoObjectExpr`) and notes whether the base is “exact” (`this`, `self`, direct var, etc.).
  - Constructors for `WeakObjectProfileTy` normalize ObjC property refs, ivars, decl refs, and message/property access.
  - `recordUseOfWeak` records reads/messages keyed by normalized weak object identity.
  - `markSafeWeakUse` recursively descends through wrapper expressions and marks the most recent matching weak read as safe.
- Capture helpers:
  - `Capture::isInitCapture()` distinguishes direct lambda init-captures from nested re-captures.
  - `CapturingScopeInfo::isVLATypeCaptured()` scans capture records for a specific `VariableArrayType`.
  - `LambdaScopeInfo::visitPotentialCaptures()` enumerates deferred capture candidates from `DeclRefExpr`, `MemberExpr`, and `FunctionParmPackExpr`.
  - `lambdaCaptureShouldBeConst()` derives implicit capture constness from explicit object parameter constness or lambda mutability.
- Dependencies visible here: AST decl/expr nodes, ObjC expressions/properties/messages, C++ lambda/coroutine expressions, and `sema` namespace scope-info classes.
- Integration role: this is bookkeeping infrastructure used while semantically analyzing bodies; later diagnostics and AST construction consult this accumulated state.
- Risks:
  - Weak-use profiling depends on matching a limited set of AST node shapes; new wrappers or expression forms can evade canonicalization.
  - `markSafeWeakUse` is order-sensitive because it marks the most recent matching read.
  - `Clear()` must stay synchronized with any newly added `FunctionScopeInfo` fields or stale state will leak across body analyses.
