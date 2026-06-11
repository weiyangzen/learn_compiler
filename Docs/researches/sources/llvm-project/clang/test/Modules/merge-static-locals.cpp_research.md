# Research: sources/llvm-project/clang/test/Modules/merge-static-locals.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-static-locals.cpp`
Purpose/role: checks static locals used as NTTP addresses in deduced return types merge across modules. Important symbols/configuration: modules `A` and `B` each define `template<int*> struct X {}; auto get() { static int n; return X<&n>(); }`, then `using T = A; using T = B;`. Dependencies/integration: self-contained pragma modules. Risks/study notes: if static locals are treated as distinct when they should merge, type aliases will conflict.
