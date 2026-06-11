# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-await.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-await.cpp`
- Purpose: comprehensive `co_await`/`co_yield` codegen test across scalar, aggregate, complex, lvalue, operator `co_await`, and handle-returning await_suspend forms.
- Key items: awaiters `suspend_always`, `suspend_maybe`, `ComplexAwaiter`, `AggrAwaiter`, `ScalarAwaiter`, `TailCallAwait`; coroutines `f0`, `f1`, `TestComplex`, `TestAggr`, `TestScalar`, `TestOpAwait`, `EndlessLoop`, `AwaitLValue`, `AwaitReturnsLValue`, `TestTailcall`; checks generated wrappers and `llvm.coro.await.suspend.*` variants.
- Role/risk/study: this is a broad behavioral map of Clang’s await lowering. Watch how result category affects storage (`sret`, scalar temps, reference temps) and how `await_suspend` return type picks different intrinsics and control-flow shapes.
