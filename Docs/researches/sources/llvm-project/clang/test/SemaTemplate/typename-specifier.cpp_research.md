# Research: sources/llvm-project/clang/test/SemaTemplate/typename-specifier.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/typename-specifier.cpp`
Purpose: primary regression file for `typename` semantics in and out of templates, including missing-`typename` diagnostics and MSVC-extension behavior. It uses local `N::A/B/C`, dependent wrappers `X`, `Y`, `D`..`H`, and namespaces that distinguish type-vs-expression parsing. Risks/study: this is diagnostic-heavy; good places to study are omitted `typename` in template arguments, base-dependent names, and expression ambiguity like `T::type_or_int * x`.
