# Research: sources/llvm-project/clang/lib/Sema/SemaCoroutine.cpp

Source group: `group-004966-ebd5c869f30f`
Grouped report: `Docs/researches/groups/group-004966-ebd5c869f30f_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaCoroutine.cpp`
Purpose: implements semantic analysis and AST lowering support for C++ coroutines: validating coroutine contexts, resolving promise/awaiter protocol pieces, synthesizing promise/allocation machinery, and constructing `CoroutineBodyStmt`.

Important symbols/configuration:
- Lookup helpers: `lookupPromiseType`, `lookupCoroutineHandleType`, `lookupCoroutineTraits`, `lookupMember`.
- Context validation: `isValidCoroutineContext`, `checkSuspensionContext`, `checkCoroutineContext`, `checkReturnStmtInCoroutine`.
- Await/yield building: `BuildOperatorCoawaitLookupExpr`, `BuildOperatorCoawaitCall`, `BuildUnresolvedCoawaitExpr`, `BuildResolvedCoawaitExpr`, `BuildCoyieldExpr`, `buildCoawaitCalls`.
- Promise/body synthesis: `buildCoroutinePromise`, `buildCoroutineParameterMoves`, `ActOnCoroutineBodyStart`, `CheckCompletedCoroutineBody`.
- `CoroutineStmtBuilder`: assembles promise decl, initial/final suspend, `get_return_object`, allocation/deallocation, `unhandled_exception`, fallthrough handling, and synthetic return paths.
- Allocation behavior is gated by `LangOpts().CoroAlignedAllocation`; exception-dependent behavior depends on `LangOpts().CXXExceptions`; MS x86 warns as unstable.

Dependencies:
- Uses many Sema expression/conversion/building facilities, `CoroutineStmtBuilder.h`, AST coroutine nodes (`CoawaitExpr`, `CoyieldExpr`, `CoreturnStmt`, `CoroutineBodyStmt`), builtin coroutine intrinsics (`__builtin_coro_*`), overload resolution, and scope tracking (`FunctionScopeInfo`).
- Interacts with standard library surface requirements: `std::coroutine_traits`, `promise_type`, `std::coroutine_handle`, `std::nothrow`, `std::align_val_t`.

Integration role:
- Drives the semantic contract between coroutine syntax and user-defined promise types.
- Converts raw `co_await` / `co_yield` / `co_return` syntax into resolved AST calls to `await_ready`, `await_suspend`, `await_resume`, `yield_value`, `return_value`, `return_void`, `initial_suspend`, `final_suspend`, etc.
- Final `CheckCompletedCoroutineBody` replaces the original body with a synthesized `CoroutineBodyStmt` wrapper used later by codegen/lowering.

Risks:
- Promise protocol lookup is diagnostic-heavy and easy to break: missing or malformed `promise_type`, `get_return_object`, `return_void`/`return_value`, `unhandled_exception`, allocator/deallocator selection.
- Allocation/deallocation selection is complex, especially aligned allocation, nothrow fallback, placement args, and ignoring type-aware operators.
- Cleanup/lifetime handling around awaiters is subtle; `ExprWithCleanups`, `MaterializeTemporaryExpr`, and `OpaqueValueExpr` are used to prevent temporaries from living incorrectly across suspend points.
- Coroutine validity depends on many context bans: constructors/destructors/main, constexpr/consteval, varargs, unevaluated contexts, catch handlers, VLAs, SEH interactions, GNU labels.

Study notes:
- Follow the lifecycle: keyword seen (`ActOnCoawaitExpr`/`ActOnCoyieldExpr`/`ActOnCoreturnStmt`) -> coroutine context establishment -> promise construction -> await protocol resolution -> end-of-function `CheckCompletedCoroutineBody` rewrite.
- `CoroutineStmtBuilder` is the best place to study synthesized coroutine structure.
- `buildCoawaitCalls` is the key semantic implementation of the awaiter protocol and temporary-lifetime strategy.
