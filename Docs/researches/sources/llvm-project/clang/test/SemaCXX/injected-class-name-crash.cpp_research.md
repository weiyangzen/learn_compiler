# Research: sources/llvm-project/clang/test/SemaCXX/injected-class-name-crash.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/injected-class-name-crash.cpp`
Purpose: parser crash regression around malformed base-specifier syntax involving an injected-class-name template definition. Symbols/config: `template <class T> struct X : public Foo<Bar { ... };` and out-of-line `X<T>::X()`. Dependencies/integration: parser recovery and template/class-name handling. Risks/study: diagnostics are intentionally rough; stability is the real goal.
