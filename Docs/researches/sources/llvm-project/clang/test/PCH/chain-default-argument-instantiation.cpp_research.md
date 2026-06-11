# Research: sources/llvm-project/clang/test/PCH/chain-default-argument-instantiation.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-default-argument-instantiation.cpp`
Purpose: regression for default argument instantiation in a chained PCH. Important symbols are template `rdar23810407::f`, `g(int a = f([] {}))`, `instantiate_once()`, and later `test()` calling `g<int>()` again. Dependencies/integration: lambda-containing default arguments, template instantiation timing, and update records. Risk/study note: default args are lazily instantiated, so chained ASTs must preserve deferred state.
