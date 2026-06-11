# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-destructor-of-final_suspend.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-destructor-of-final_suspend.cpp`
- Purpose: regression for destroying `final_suspend` awaiter objects correctly.
- Key items: `gen::promise_type::final_awaiter` with nontrivial destructor, `maybe_throwing(bool)`, `no_throwing()`; checks destroy function branches and absence of stray behavior in resume path.
- Role/risk/study: interesting because the final awaiter object lifetime spans split coroutine pieces; bugs here affect destroy ABI, not just source semantics.
