# Research: sources/llvm-project/clang/test/CIR/CodeGen/coro-task.cpp

Source group: `group-005056-e9e3def07b71`
Grouped report: `Docs/researches/groups/group-005056-e9e3def07b71_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/coro-task.cpp`
- Purpose: large coroutine regression suite for CIR over a Folly-like `Task<T>` model, covering initial/final suspend, `co_await`, `co_yield`, `co_return`, cleanup scopes, lambdas, function pointers, destructors, and complex-valued await results.
- Important symbols/config: CIR coroutine constructs include `cir.func coroutine`, `cir.await(init|user|yield|final, ...)`, `cir.coro.body`, `cir.co_return`, cleanup scopes, and builtin coroutine hooks (`__builtin_coro_id/alloc/size/begin/end/free`).
- Dependencies: coroutine library surface is stubbed locally (`coroutine_handle`, `suspend_always`, `Task<T>`, `optional`, `string`), plus backend coroutine intrinsics visible in OGCG checks.
- Integration role: this is effectively the main executable spec for CIR coroutine lowering structure before LLVM coroutine passes.
- Risks: very implementation-sensitive; many checks depend on exact temporary layout, cleanup nesting, and promise protocol sequencing. The file also contains FIXME comments and only partial CIR support notes.
- Study notes: `silly_task` is the base pattern; `yield1`, `go1`, `go1_lambda`, `go4`, and `co_return_with_dtor` each isolate a distinct coroutine feature; `complex_co_await` is the notable ABI-adjacent case for complex resume values.
