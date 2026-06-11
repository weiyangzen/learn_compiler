# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-symmetric-transfer-04.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-symmetric-transfer-04.cpp`
- Purpose: same symmetric-transfer property as `-03`, but with additional nontrivial `Task` state (`stuff`).
- Key items: `Task` now stores `handle` and `int stuff`, coroutine `task0`.
- Role/risk/study: guards against layout/state additions breaking tail-call eligibility.
