# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-pointer-to-const-ref-member.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-pointer-to-const-ref-member.cpp`
Purpose: regression for calling ref-qualified member functions through pointer-to-member on prvalues. Important symbols are `X::ref`, `cref`, `cvref`, plus both direct-call and `(obj.*pmf)()` forms. Integration role is overload/ref-qualifier enforcement consistency.
