# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-unused.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-unused.cpp`
Purpose: ensures deleted/defaulted functions do not spuriously trigger `-Wunused-parameter` diagnostics. Important symbols are class `A` with deleted template specialization `SetX(A)` and class `B` with out-of-line defaulted copy ctor. Dependencies are warning suppression around synthesized or special-member-like declarations. Integration role: protects warning hygiene in sema for code patterns that declare parameters but never use them because the function is deleted/defaulted. Study note: the file deliberately expects no diagnostics.
