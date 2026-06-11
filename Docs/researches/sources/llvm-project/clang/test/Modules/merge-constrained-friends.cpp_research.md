# Research: sources/llvm-project/clang/test/Modules/merge-constrained-friends.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-constrained-friends.cpp`
Purpose/role: checks friend function templates constrained by requires-clauses merge correctly across module import and new instantiations. Important symbols/configuration: exported template `A<N>` derives from `B` and defines friend `f(B)` and friend template `g<M>(B)` with static local `result`; `Use.cpp` imports `A`, rechecks pointer inequality/value equality, and instantiates `A<4>`. Dependencies/integration: both full and reduced BMI builds. Risks/study notes: friend entities synthesized from separate class template instantiations must stay distinct but lookup-consistent.
