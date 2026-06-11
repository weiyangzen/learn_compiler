# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-init-await-nontrivial-return.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-init-await-nontrivial-return.cpp`
- Purpose: checks cleanup/exception tracking for nontrivial `initial_suspend().await_resume()` return values.
- Key items: `NontrivialType`, `NontrivialTypeWithThrowingDtor`, `can_throw::Task`, templated `NoexceptResumeTask<R>`, namespaces `no_throw` and `throwing_dtor`.
- Role/risk/study: subtle point is that noexcept on `await_resume` is not enough if the returned temporary’s destructor can throw; codegen tracks both sources of exceptional cleanup.
