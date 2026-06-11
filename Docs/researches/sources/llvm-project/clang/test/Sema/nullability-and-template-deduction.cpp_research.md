# Research: sources/llvm-project/clang/test/Sema/nullability-and-template-deduction.cpp

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/nullability-and-template-deduction.cpp`
- Purpose: verifies `_Nonnull` on template parameter types does not break template argument deduction through inheritance.
- Key symbols: `Base<T>`, `Derived<T>`, `foo(Base<T> *_Nonnull)`, `bar(Base<T> *)`.
- Integration/risk/study: targeted regression for nullability sugar surviving template matching.
