# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-return-voidtype-initlist.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-return-voidtype-initlist.cpp`
- Purpose: regression for `co_return` with braced-init-list into a non-void return-value type under coroutine machinery.
- Key items: obfuscated template setup around `f<std::b<std::c<int,int>>>`, promise `j`, coroutine `J<bc>::bo`, `ax`, `co_return{0, co_await ax(...)}`
- Role/risk/study: exercises complex AST formation rather than readable coroutine logic; key check is that `return_value` gets called on the promise.
