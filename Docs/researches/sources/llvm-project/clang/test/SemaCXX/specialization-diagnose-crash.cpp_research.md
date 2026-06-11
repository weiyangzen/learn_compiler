# Research: sources/llvm-project/clang/test/SemaCXX/specialization-diagnose-crash.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/specialization-diagnose-crash.cpp`
Reduced template-partial-specialization regression ensuring that a failed `decltype(X<T2>{T1()})` specialization path does not crash and correctly reports a deleted constructor when forming `Variant<V1, V2>()`. Important symbols are `Variant<T1,T2,void>`, the partial specialization, and `V2`’s reference member making aggregate construction invalid. Integration role is template specialization matching and diagnostic stability under substitution-dependent class templates.
