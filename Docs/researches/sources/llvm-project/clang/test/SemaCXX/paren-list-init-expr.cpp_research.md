# Research: sources/llvm-project/clang/test/SemaCXX/paren-list-init-expr.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/paren-list-init-expr.cpp`
AST-shape test for parenthesized aggregate init inside a template-instantiated `new Node(0)`. `FileCheck` expects a `CXXParenListInitExpr` in both template pattern and instantiation. Integration is AST construction fidelity rather than diagnostics.
