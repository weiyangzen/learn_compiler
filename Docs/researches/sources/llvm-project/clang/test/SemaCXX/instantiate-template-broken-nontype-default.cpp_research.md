# Research: sources/llvm-project/clang/test/SemaCXX/instantiate-template-broken-nontype-default.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/instantiate-template-broken-nontype-default.cpp`
Purpose: no-crash test for CTAD and deduction-guide diagnostics when a non-type template parameter’s type is itself invalid. Symbols/config: undeclared `Missing`, template `Klass<T, Missing b = a>`, and `Klass foo{5};`. Dependencies/integration: parser/Sema recovery for malformed template parameter lists while still synthesizing deduction-guide notes. Risks/study: the recovered “`int b = <recovery-expr>()`” wording is part of the expected behavior.
