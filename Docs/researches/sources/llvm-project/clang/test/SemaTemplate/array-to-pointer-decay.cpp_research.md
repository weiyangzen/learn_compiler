# Research: sources/llvm-project/clang/test/SemaTemplate/array-to-pointer-decay.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/array-to-pointer-decay.cpp`
No-diagnostics regression ensuring normal array-to-pointer decay works in templates, including member access through single-element arrays and temporary struct-return arrays. `foo<i>()`, `sanitize<Type>()`, and `use(getChars().x)` cover typical template and temporary-expression cases. Integration role is basic expression Sema around dependent arrays and decay.
