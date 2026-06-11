# Research: sources/llvm-project/clang/test/SemaCXX/return-stack-addr.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/return-stack-addr.cpp`
Broad warning test for returning addresses or references to locals, array elements, locals hidden behind casts, lambdas capturing locals by reference, and member aggregates carrying local addresses. Important groups are the `ret_local*` helpers, lambda-return cases in `ret_from_lambda`, and `HoldsPointer`/`PR47861` lifetime diagnostics. Integration role is stack-address escape detection with C++23-specific reference-binding differences; risk is cross-version behavior, explicitly split by `cxx11_20` vs `cxx23`.
