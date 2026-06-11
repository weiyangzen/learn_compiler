# Research: sources/llvm-project/clang/test/SemaTemplate/recovery-crash.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/recovery-crash.cpp`
Mixed crash-recovery regressions for template parsing and dependent lookup. Key cases are missing `this->` recovery in `B<T2>::Work(x)`, malformed class template syntax in `PR16134`, local classes in dependent bases in `PR16225`, bad out-of-line member definition matching in `test1`, and misuse of `template` on a class template name in `GH135621`. Integration role is resilience: reject bad code without assertion failures or pathological cascades.
