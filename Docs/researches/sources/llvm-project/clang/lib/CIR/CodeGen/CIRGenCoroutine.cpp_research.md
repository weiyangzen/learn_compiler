# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCoroutine.cpp

Source group: `group-004859-1d8baf40a45e`
Grouped report: `Docs/researches/groups/group-004859-1d8baf40a45e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCoroutine.cpp`
Purpose: coroutine lowering into high-level CIR coroutine/await operations plus coroutine builtin calls.

- Important symbols: private `CGCoroData`, `emitCoroutineBody`, `emitCoroIDBuiltinCall`, `emitCoroAllocBuiltinCall`, `emitCoroBeginBuiltinCall`, `emitCoroEndBuiltinCall`, `emitCoroFreeBuiltin`, `emitCoawaitExpr`, `emitCoyieldExpr`, `emitCoreturnStmt`, `emitCoroutineFrame`.
- Coroutine state tracked here: current await kind, builtin `coro.id` call, `coro.begin` result, `co_return` count, optional exception handler stmt, and last `coro.free` call for delete emission.
- RAII helpers: `ParamReferenceReplacerRAII` rewrites parameter references to parameter-copy locals; `CallCoroDelete` pushes deallocation cleanup that post-processes emitted dealloc code around `coro.free`.
- CIR ops used: `cir::CoroBodyOp`, `cir::AwaitOp`, `cir::CoReturnOp`, plus generic `cir::IfOp`/`YieldOp`. Lowering is intentionally structural rather than direct LLVM coroutine intrinsic sequencing.
- Integration role: translates `CoroutineBodyStmt` and suspend expressions into CIR constructs while preserving promise initialization ordering and cleanup behavior.
- Configuration/semantic constraints: function is marked coroutine on the `cir::FuncOp`; allocation and initial suspend are emitted before user body; final suspend is conditioned on fallthrough/coreturn tracking.
- Risks: many NYI paths remain, including alloc-failure return handling, exceptions in coroutines, `await_suspend` veto, aggregate resume results, and general `emitCoroutineFrame`. There is also a suspicious local comment/logic mismatch around `canFallthrough`.
- Study notes: read `emitCoroutineBody` first, then `emitSuspendExpression`; those two define nearly all observable coroutine structure.
