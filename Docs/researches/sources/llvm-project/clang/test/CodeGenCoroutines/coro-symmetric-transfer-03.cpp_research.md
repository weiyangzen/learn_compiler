# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-symmetric-transfer-03.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-symmetric-transfer-03.cpp`
- Purpose: checks final-suspend symmetric transfer produces `musttail` in optimized resume code.
- Key items: `Task::promise_type::FinalAwaiter`, `Task::Awaiter`, `task0`.
- Role/risk/study: ABI-sensitive because proper symmetric transfer requires tail-call shape after splitting.
