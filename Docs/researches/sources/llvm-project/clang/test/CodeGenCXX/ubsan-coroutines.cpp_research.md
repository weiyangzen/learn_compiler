# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-coroutines.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-coroutines.cpp`
This is a crash-regression test: compiling a coroutine under `-fsanitize=null` and running LLVM coroutine passes must succeed. It supplies minimal `std::coroutine_traits`, `coroutine_handle`, `suspend_always`, `task`, and `awaitable` scaffolding plus `main()`. There are no fine-grained IR assertions; the risk under test is pass-pipeline instability, not semantics.
