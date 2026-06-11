# Research: sources/llvm-project/clang/lib/Sema/SemaStmt.cpp

Source group: `group-004979-b2fa3e740952`
Grouped report: `Docs/researches/groups/group-004979-b2fa3e740952_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaStmt.cpp`

This is Clang Sema’s main statement-analysis implementation. It converts parsed statement forms into AST nodes, enforces language rules, and emits targeted diagnostics for statement semantics across C, C++, ObjC, CUDA, OpenMP/OpenACC, coroutines, SEH, and newer features like `if consteval`, `defer`, range-for lifetime extension, and `musttail`.

Important symbols and flows:
- Basic builders: `ActOnExprStmt`, `ActOnDeclStmt`, `ActOnNullStmt`, `ActOnCompoundStmt`, `ActOnIfStmt`, `ActOnWhileStmt`, `ActOnDoStmt`, `ActOnForStmt`, `ActOnStartOfSwitchStmt`, `ActOnFinishSwitchStmt`, `BuildReturnStmt`.
- Unused-result diagnostics are centralized in `DiagnoseUnused`, with special handling for `[[nodiscard]]` / `warn_unused_result`, pure/const calls, comparisons, ObjC messaging, OpenMP pseudo-objects, volatile loads, and typo-prone `(void*)` casts.
- `musttail` validation is substantial: `checkAndRewriteMustTailAttr` and `checkMustTailAttr` verify the return is a direct tail-call-compatible call, check caller/callee prototypes, calling conventions, variadics, `this`-parameter shape, return/parameter similarity, forbidden destructors/constructors, and lifetime hazards in arguments.
- Switch handling is one of the densest areas: `CheckSwitchCondition`, `ActOnCaseExpr`, `ActOnFinishSwitchStmt`, `AdjustAPSInt`, `checkCaseValue`, enum exhaustiveness / duplicate / overlap checks, mixed-enum warnings, closed-enum membership checks, and unreachable `default` detection.
- Range-for support spans parsing to desugaring: `ActOnCXXForRangeStmt`, `BuildCXXForRangeStmt`, `BuildNonArrayForRange`, `FinishForRangeVarDecl`, and copy/reference diagnostics. It handles arrays, member/non-member `begin/end`, `co_await`, Objective-C collection fallback, C++17 begin/end type relaxation, and C++23 temporary lifetime extension.
- Return semantics cover NRVO / implicit move / deduced return types: `getNamedReturnInfo`, `getCopyElisionCandidate`, `PerformMoveOrCopyInitialization`, `DeduceFunctionTypeFromReturnExpr`, `ActOnCapScopeReturnStmt`, `BuildReturnStmt`.

Dependencies and integration role:
- Heavily coupled to AST node creation (`Stmt`, `Expr`, `Decl` families), type system utilities, diagnostics, and `FunctionScopeInfo` / `Scope`.
- Uses feature-specific Sema helpers such as `SemaCUDA`, `SemaObjC`, `SemaOpenMP`, ARC lifetime inference, and `checkExprLifetimeMustTailArg`.
- This file is the semantic bridge between parser-produced statement forms and a semantically valid AST that later analysis/codegen depends on.

Risks and tricky areas:
- Many code paths are language-mode gated; behavior changes materially across C89/C99/C++11/C++17/C++23, ObjC ARC, OpenACC/OpenMP, CUDA, and MSVC compatibility.
- `musttail` checking is fragile by nature: small type/calling-convention mismatches or hidden cleanups can invalidate it, and the code rewrites return expressions after validation.
- Switch diagnostics normalize values through promotions and sign/width adjustment; bugs here can surface as false duplicate/missing-case warnings.
- Range-for desugaring has multiple recovery paths, including speculative dereference rebuilding; template-instantiation behavior is intentionally deferred in places.
- Return-type deduction and implicit-move logic are intertwined with recovery and compatibility workarounds, especially C++23 simpler implicit moves and MSVC STL suppression.

Study notes:
- Read this file by feature cluster, not top-to-bottom: unused diagnostics, control-flow statements, switch, loops/range-for, returns, exceptions/captured regions.
- `FunctionScopeInfo` state mutation is a recurring theme: switch stack, branch-protected scope flags, first return location, coroutine state, compound-scope FP options.
- Many “ActOn…” entry points build partially validated AST first, then perform deeper semantic checks during corresponding “Finish…” functions.
