# Research: sources/llvm-project/clang/test/CodeGenCXX/block.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/block.cpp`
Crash-only smoke test for blocks capturing a `__block` C++ object under both Itanium and MS ABI. `Test` has virtual and copy behavior, `main` captures `t` and calls `t.use()` inside a block, but there are no semantic checks beyond successful emission. Integration role is broad stability coverage for block capture of non-trivial C++ types.
