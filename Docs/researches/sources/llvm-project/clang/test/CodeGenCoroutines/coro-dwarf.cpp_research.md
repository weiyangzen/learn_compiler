# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-dwarf.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-dwarf.cpp`
- Purpose: baseline DWARF emission test for coroutine source variables and generated wrapper arguments.
- Key items: `MoveOnly`, `MoveAndCopy`, `f_coro`, generated `__await_suspend_wrapper__init/final`; checks `DILocalVariable` entries for user args and `__promise`.
- Role/risk/study: shows how split helper functions get their own debug scopes; copy-only support is explicitly marked unsupported in source comments.
