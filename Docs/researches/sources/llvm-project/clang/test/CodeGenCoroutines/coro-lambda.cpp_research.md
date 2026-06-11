# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-lambda.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-lambda.cpp`
- Purpose: proves a coroutine lambda inside a function template is synthesized correctly.
- Key items: templated `SyncAwait`, local lambda `AwaitAsync`, `Task`, `suspend_always`, call site `f()`.
- Role/risk/study: integration between templates, lambdas, and coroutine transformation; generated lambda coroutine body is emitted as `linkonce_odr`.
