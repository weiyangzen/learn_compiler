# Research: sources/llvm-project/clang/test/PCH/delayed-pch-instantiate.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/delayed-pch-instantiate.cpp`
Purpose: ensures template instantiations triggered during PCH build are delayed if the definition is only available in the consuming TU. Important symbols are `A::foo() { bar<0>(); }`, declaration-only `template<int N> void bar();`, later definition of `A::bar`, and `test(A*)`. Dependencies/integration: deferred instantiation queues across PCH boundary and CodeGen. Risk/study note: if Clang instantiates too early, it would fail or lose the body.
