# Research: sources/llvm-project/clang/test/SemaCXX/cxx03-cxx11-attr.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx03-cxx11-attr.cpp`
Purpose: confirms selected C++11 attribute parsing helpers work even in C++03 mode. Important symbols are `__has_cpp_attribute(nodiscard)` and `[[gnu::assume_aligned(4)]]` on `g()`. Dependencies are Clang extension support in pre-C++11 dialects. Integration role: prevents front-end regressions where feature-test macros or attribute argument parsing become tied too strictly to the active language version. Study note: this is intentionally tiny because the target is parser/feature gating, not semantic depth.
