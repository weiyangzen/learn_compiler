# Research: sources/llvm-project/clang/test/Parser/cxx-ambig-decl-expr.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-ambig-decl-expr.cpp`
Purpose: active ambiguity/regression suite for declaration-vs-expression parsing in C++. It covers template-id address-taking, unknown types in trailing return types, array declarator vs subscript ambiguities, `_Atomic` pointer declarations, and a trailing-brace function-body ambiguity inside a template. Integration role is tentative parsing and semantic disambiguation in tricky declarator contexts.
