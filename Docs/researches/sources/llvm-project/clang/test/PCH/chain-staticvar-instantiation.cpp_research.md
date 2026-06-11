# Research: sources/llvm-project/clang/test/PCH/chain-staticvar-instantiation.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-staticvar-instantiation.cpp`
Purpose: regression for template static data member instantiation across chained PCH phases. Important symbols are `NS::TS<_Tp,__v>::value`, definition of that member, `TS<int,2> g1`, then `g2` and `g3` reading `TS<int,2>::value` in later phases. Dependencies/integration: static member instantiation/definition state and chained update records. Risk/study note: warning in main file confirms later phase is reached while earlier instantiation data remains valid.
