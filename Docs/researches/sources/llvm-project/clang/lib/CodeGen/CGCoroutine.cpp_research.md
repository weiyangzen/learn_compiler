# Research: sources/llvm-project/clang/lib/CodeGen/CGCoroutine.cpp

Source group: `group-004875-bcddb279f2a9`
Grouped report: `Docs/researches/groups/group-004875-bcddb279f2a9_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCoroutine.cpp`

- **Purpose:** Lowers Clang coroutine AST nodes into LLVM coroutine IR. It builds `llvm.coro.*` intrinsic sequences for allocation, begin/suspend/end/free, emits wrapper code for `await_suspend`, manages promise/get-return-object setup, parameter-copy handling, cleanup paths, and the special control flow around `co_await`, `co_yield`, and `co_return`.

- **Core state:** `CGCoroData` is the per-coroutine scratch object. It tracks await numbering for readable IR labels, `CoreturnCount`, suspend/final/cleanup jump destinations, optional promise `unhandled_exception` handler, `ResumeEHVar` for init-suspend `await_resume` exceptions, and the key intrinsic results `CoroId`, `CoroBegin`, `LastCoroFree`. `createCoroData` enforces one logical coroutine identity per function and diagnoses illegal builtin mixing.

- **Await lowering path:** `emitSuspendExpression` is the main lowering routine used by `EmitCoawaitExpr`, `EmitCoyieldExpr`, `EmitCoawaitLValue`, and `EmitCoyieldLValue`. It:
  - binds the common awaiter expression through `OpaqueValueMappingData`,
  - emits `await_ready`,
  - emits `llvm.coro.save`,
  - synthesizes an internal `__await_suspend_wrapper__...` helper via `generateAwaitSuspendWrapper`,
  - calls one of `llvm.coro.await_suspend_{void,bool,handle}`,
  - emits `llvm.coro.suspend` and a 3-way continuation switch (`resume`, `destroy`, `suspend-return`),
  - routes cleanup through `CleanupJD`,
  - emits `await_resume`, optionally wrapped in synthesized try/catch when init suspend resume can throw and the promise defines an exception handler.
  `AwaitKind` plus `buildSuspendPrefixStr` drive stable block naming like `await.ready` / `yield.cleanup`.

- **Throw-analysis helpers:** `FunctionCanThrow` and `StmtCanThrow` are local conservative analyses used to decide whether runtime calls can be emitted nounwind and whether extra exception-handling IR is needed around resume/suspend expressions. They only inspect visible AST structure, so they bias toward “may throw”.

- **`co_return` handling:** `EmitCoreturnStmt` increments `CoreturnCount`, forces evaluation of void operands for side effects, emits the promise return call (`S.getPromiseCall()`), then branches to `FinalJD` so all `co_return`s converge on final suspend logic.

- **Await-suspend wrapper generation:** `generateAwaitSuspendWrapper` creates an internal LLVM function with two implicit `void*` params: awaiter address and frame address. It binds the awaiter opaque value, exposes frame pointer through `CurAwaitSuspendWrapper.FramePtr` for `__builtin_coro_frame`, emits the original suspend expression, and always inlines the helper. This isolates asynchronous `await_suspend` execution from later coroutine transforms.

- **Parameter-copy remapping:** `GetParamRef` plus `ParamReferenceReplacerRAII` rewrite `LocalDeclMap` so later codegen resolves original parameters to their coroutine-frame copies produced by `S.getParamMoves()`. The destructor restores the original mapping. This is important because promise construction and coroutine body must observe copied parameters, while original stack parameter allocas are explicitly marked `MD_coro_outside_frame`.

- **Cleanup helpers:**  
  - `CallCoroEnd` inserts `llvm.coro.end` in EH cleanup regions and handles WinEH funclet bundles versus landingpad-mode branching through `llvm.coro.is_in_ramp`.  
  - `CallCoroDelete` emits conditional deallocation of the coroutine frame by relocating the captured `coro.free` result and branching on non-null before executing the deallocation stmt, then calls `llvm.coro.dead`.

- **Return-object management:** `GetReturnObjectManager` encodes the subtle sequencing rules for `get_return_object()` versus `initial_suspend`. It supports:
  - direct emission when coroutine return type matches GRO type,
  - delayed temporary storage when types differ,
  - conditional cleanup activation via `gro.active`,
  - late conversion in `EmitGroConv`, which checks `llvm.coro.is_in_ramp()` to decide when the caller-visible return object must be materialized.

- **Top-level body lowering:** `EmitCoroutineBody` constructs the coroutine CFG: `coro.alloc`, `coro.init`, `coro.final`, `coro.cleanup`, `coro.ret`, plus optional pre-GRO-conversion block. It emits `coro_id`, conditional `coro_alloc`, user allocation / alloc-failure return, `coro_begin`, parameter copies, promise construction, GRO init, init suspend, body or synthesized try/catch around body, final suspend if needed, cleanup, and terminal `coro_end`. It also marks the LLVM function `presplitcoroutine` and optionally `coroDestroyOnlyWhenComplete` from `CoroOnlyDestroyWhenCompleteAttr`.

- **Builtin/intrinsic bridge:** `EmitCoroutineIntrinsic` patches frontend builtin calls to LLVM intrinsics, especially token-typed APIs that C/C++ builtins cannot express directly. It substitutes remembered `CoroId`/`CoroBegin`, injects `token none` where needed, records emitted `coro_id`/`coro_begin`/`coro_free`, and diagnoses misuse when prerequisite intrinsics were not emitted earlier.

- **Dependencies and integration role:** This file sits in Clang CodeGen and depends heavily on `CodeGenFunction`, EH cleanup machinery, debug-info plumbing, AST coroutine nodes (`CoroutineBodyStmt`, `CoroutineSuspendExpr`, `CoreturnStmt`, `CXXTryStmt`), and LLVM coroutine intrinsics. It is the bridge from semantic coroutine ASTs to the LLVM coroutine lowering pipeline, so its correctness directly affects ABI shape, control-flow correctness, allocation elision opportunities, EH behavior, and debug parameter mapping.

- **Risks / delicate spots:**  
  - Exception-path correctness is subtle: init-suspend `await_resume` uses synthesized try/catch plus `ResumeEHVar`; mistakes here can skip or double-run body logic.  
  - `CallCoroDelete` relies on deallocation code actually referencing `coro.free`; otherwise it emits a frontend error.  
  - `ParamReferenceReplacerRAII` restores locals with `insert`, which assumes saved keys are absent or insertion semantics are sufficient; this is easy to misunderstand when modifying mapping behavior.  
  - GRO conversion logic rewires CFG using `replaceAllUsesWith` and PHIs around `FinalExit`; that control flow is fragile and tightly coupled to block predecessor structure.  
  - Several paths depend on metadata like `MD_coro_outside_frame` and function flags like `setPresplitCoroutine`; omitting them would silently break backend coroutine transforms.

- **Study notes:** Start from `EmitCoroutineBody`, then trace calls into `emitSuspendExpression`, `GetReturnObjectManager`, `CallCoroDelete`, and `EmitCoroutineIntrinsic`. Pay attention to which emitted values are frontend bookkeeping versus required LLVM coroutine protocol (`coro_id` token, `coro_begin` frame pointer, `coro_suspend` switch result, `coro_end` placement). This file is mostly about preserving exact sequencing and lifetime semantics while packaging them into a backend-friendly CFG.
