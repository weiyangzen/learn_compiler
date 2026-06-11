# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro4.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-gro4.cpp`
- Purpose: ensures the return object destructor runs only in the ramp function, not resume/destroy pieces.
- Key items: `task` destructor calling `gro_destroy()`, wrapper return type `wrapper`, coroutine `fn()`.
- Role/risk/study: split-function ownership boundary test; regressions duplicate side effects or leak ownership assumptions into resume/destroy stubs.
