# Research: sources/llvm-project/clang/test/Index/annotate-nested-name-specifier.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/annotate-nested-name-specifier.cpp`
Extensive token-annotation matrix for nested-name specifiers, namespace aliases, dependent `typename`/`template`, using declarations/directives, pseudo-destructors, unresolved vs resolved overloaded refs, and dependent template-template arguments. It is a major regression surface for correct token-to-AST mapping in qualified C++ names.
