# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro.cpp`
- Purpose: detailed tests for get-return-object (GRO) lifetime, delayed conversion, eager RVO, and CWG2563 behavior.
- Key items: `GroType`, `std::coroutine_traits<int>::promise_type`, coroutine `f`, `invoker`/`g`, `gh148953::Task`/`example`; checks `!coro.outside.frame`, GRO active flag, late conversion to function return type, and eager initialization when GRO matches return object type.
- Role/risk/study: this is one of the densest lifetime tests. Focus on where GRO storage lives, when it is converted/destroyed, and when the front end can elide temporary state entirely.
