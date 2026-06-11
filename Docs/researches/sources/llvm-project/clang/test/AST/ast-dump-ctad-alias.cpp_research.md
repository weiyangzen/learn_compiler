# Research: sources/llvm-project/clang/test/AST/ast-dump-ctad-alias.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-ctad-alias.cpp`
Purpose: regression suite for class template argument deduction through alias templates, especially transformed requires-clauses and template-parameter depth/index rewriting. Key symbols are `Out::Inner`, `Out2::AInner`, `AFoo3`, `AFoo`, `BFoo`, and namespaces `GH90209`/`GH124715`; checks focus on synthesized deduction guides and correct substitution in constraints like `Concept<T,V>` and `invocable<U, Args...>`. Integration is alias-CTAD synthesis; risk is high because template-depth bookkeeping is easy to regress.
