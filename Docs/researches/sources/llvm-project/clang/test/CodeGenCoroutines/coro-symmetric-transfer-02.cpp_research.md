# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-symmetric-transfer-02.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-symmetric-transfer-02.cpp`
- Purpose: verifies cleanup correctness when multiple switch cases each `co_await` and can symmetric-transfer.
- Key items: `Task`, `Awaiter`, `foo`, `bar`; checks each case has separate suspend/cleanup flow and awaiter destruction.
- Role/risk/study: CFG duplication across switch arms is the core stressor; risk is sharing the wrong cleanup or leaking awaiters.
