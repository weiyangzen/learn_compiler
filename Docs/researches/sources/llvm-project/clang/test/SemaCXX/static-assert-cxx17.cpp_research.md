# Research: sources/llvm-project/clang/test/SemaCXX/static-assert-cxx17.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/static-assert-cxx17.cpp`
C++17 diagnostic test for failed `static_assert` requirement printing with inline variables, dependent arrays, aggregate/value expressions, destructor-type expressions, and constexpr function templates. Important symbols are `S1`, `global_inline_var`, `S2::var`, `foo`–`foo6`, `X<T>`, and `constexpr_return_false`. Integration role is quality of failed-requirement text in C++17 constant expressions; study note is that many assertions are chosen specifically to exercise printed spellings, not just failure.
