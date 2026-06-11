# Research: sources/llvm-project/clang/test/CXX/drs/cwg177x.cpp

Source group: `group-005093-e257626da25f`
Grouped report: `Docs/researches/groups/group-005093-e257626da25f_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg177x.cpp`
Purpose: AST-dump regression for CWG1772 and CWG1779, specifically the type/value attached to `__func__` inside lambdas, generic lambdas, and templates. Important symbols are `cwg1772::x`, `func`, `FuncTemplate`, `ClassTemplate<T>`, and the generic lambda in `contains_generic_lambda`; `FileCheck` matches `PredefinedExpr` nodes and the dependent type of `__func__`. Dependencies are `-ast-dump` output stability and C++11/C++14 lambda machinery. Integration role: parser/AST regression ensuring `__func__` is bound to `operator()` for lambdas and remains dependent in templated contexts; risks/study notes: AST text is inherently brittle, so front-end representation changes can require synchronized check updates even if semantics stay correct.
