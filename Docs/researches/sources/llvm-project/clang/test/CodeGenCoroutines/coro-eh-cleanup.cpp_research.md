# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-eh-cleanup.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-eh-cleanup.cpp`
- Purpose: EH cleanup lowering test for Windows funclets and Itanium landingpads.
- Key items: `coro_t`, `Cleanup`, `may_throw`, coroutine `f`; separate CHECK prefixes for MSVC and LPAD targets.
- Role/risk/study: good cross-ABI comparison of coroutine exception cleanup. The important integration role is ensuring `llvm.coro.end` lands in the correct funclet/landingpad context.
