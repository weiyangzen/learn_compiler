# Research: sources/llvm-project/clang/test/SemaCXX/ptrauth-qualifier.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-qualifier.cpp`
Broad semantic test for `__ptrauth` qualifiers on pointers, unions, constexpr evaluation, lambdas, concepts, and assignment compatibility. Macros `AQ`, `AQ2`, and `IQ` define the qualifier variants; important scenarios are deleted union special members, composite-type formation, call diagnostics, lambda capture type deduction, constrained templates, and constexpr assignment failure in `test_ptrauth_conflict`. This is central coverage for qualifier-aware type system behavior under ptrauth; risk is high diagnostic coupling because one qualifier rule affects overload resolution, triviality, constexpr, and concepts at once.
