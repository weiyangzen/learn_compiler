# Research: sources/llvm-project/clang/test/SemaTemplate/default-expr-arguments-2.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/default-expr-arguments-2.cpp`
Purpose: AST-dump regression ensuring constructor default arguments are instantiated even when the enclosing function type is otherwise non-dependent.

- Configuration: `%clang_cc1 -ast-dump | FileCheck`.
- Important symbols: `PR6733::bar<T>::bar(int x = kSomeConst)` and local variable `tmp`.
- Dependencies: default function argument instantiation and AST emission.
- Integration role: guards against dropping the `CXXDefaultArgExpr` for instantiated constructor calls.
- Risks: structural/AST-focused rather than semantic.
- Study notes: the important check is presence of `CXXDefaultArgExpr` on `bar<int> tmp;`.
