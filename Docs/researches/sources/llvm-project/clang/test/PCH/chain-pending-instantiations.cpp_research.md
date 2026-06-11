# Research: sources/llvm-project/clang/test/PCH/chain-pending-instantiations.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-pending-instantiations.cpp`
Purpose: regression ensuring pending template instantiations survive chained PCHs into codegen. Important symbols are CRTP base `A<Derived>::get`, `B : A<B>`, `D::run()` calling `get()`, and `main()`. Dependencies/integration: queued member template instantiation across chained ASTs. Risk/study note: if pending work is dropped, codegen misses `_ZN1AI1BE3getEv`, which this test checks.
