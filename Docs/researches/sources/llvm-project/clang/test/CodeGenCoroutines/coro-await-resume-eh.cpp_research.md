# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-await-resume-eh.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-await-resume-eh.cpp`
- Purpose: validates P0664 exception handling for exceptions thrown after initial suspend, specifically in `await_resume`.
- Key items: `throwing_awaitable`, `throwing_task`, `noexcept_awaitable`, `noexcept_task`; checks synthetic `RESUMETHREW` tracking, catch/unhandled_exception path, and absence of that machinery when `await_resume` is `noexcept`.
- Role/risk/study: this is EH-specific lowering logic, not user-visible semantics only; important study point is that `await_resume noexcept` materially simplifies emitted IR.
