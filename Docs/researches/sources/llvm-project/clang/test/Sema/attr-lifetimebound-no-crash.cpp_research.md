# Research: sources/llvm-project/clang/test/Sema/attr-lifetimebound-no-crash.cpp

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-lifetimebound-no-crash.cpp`
Purpose: crash-regression test for `[[clang::lifetimebound]]` on a templated subscript operator returning `decltype(data[index])`. Important symbols are `Bar<T>::operator[]` and the trivial `main` use. Integration role: this file exists to prove the attribute does not crash Sema/analysis in this template/decltype path rather than to check warnings. Study note: `expected-no-diagnostics` is the entire contract here.
