# Research: sources/llvm-project/clang/test/SemaTemplate/typename-specifier-3.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/typename-specifier-3.cpp`
Purpose: regression coverage for `typename` in expression-like contexts, missing `template`, and pre-/post-C++17 parsing differences. Important areas are `a<T>::b`, invalid `typename T::a`, PR12884 dependent nested template names, and alias-preservation diagnostics in `preserve_keyword`. Risks/study: this file is about parser disambiguation, extension warnings, and keeping `typename` text stable in diagnostics.
