# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-await-elidable.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-await-elidable.cpp`
- Purpose: tests `[[clang::coro_await_elidable]]` and `[[clang::coro_await_elidable_argument]]`.
- Key items: elidable `Task<T>`, nested `Awaiter`, `FinalAwaiter`, `callee`, `elidable`, `nonelidable`, `addTasks`, `sumAll`, parenthesized expressions, operator overload `operator|`; checks `coro_elide_safe` only on eligible prvalue await chains.
- Role/risk/study: this file drives HALO-style await elision annotations through many AST shapes; key risk is losing elidability through parentheses, packs, or overloaded operators.
