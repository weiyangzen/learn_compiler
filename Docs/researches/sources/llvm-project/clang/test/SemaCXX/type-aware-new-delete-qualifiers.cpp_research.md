# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-qualifiers.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-new-delete-qualifiers.cpp`
Purpose: checks that cv-qualifiers and `_Atomic` are stripped or matched correctly when forming typed-allocation lookup types. Important symbols: `VerifyQualifiers` member/global typed operators with `static_assert`s on deduced `T`, atomic test types `TestAtomic1/2`, and deleted global typed operators for `int`. Dependencies/integration: C++26 typed allocation plus `_Atomic`; verifies lookup normalizes cv-qualifiers on object type but can distinguish atomic specializations where declared. Risks/study notes: valuable for the exact type-transformation rule applied before building `std::type_identity<T>`.
