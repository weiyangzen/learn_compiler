# Research: sources/llvm-project/clang/test/SemaTemplate/default-expr-arguments-3.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/default-expr-arguments-3.cpp`
Purpose: AST-dump regression for instantiated default function arguments inside lambdas and local classes within templates.

- Configuration: C++14 `-verify -ast-dump | FileCheck`; no diagnostics expected.
- Important symbols: `PR28795::func`, `class2<T>::bar`, `f1<T>` and local enum `foo`.
- Dependencies: lambda/local-class instantiation, enum-scope references in default args, AST dumping.
- Integration role: ensures default arguments referencing local enum constants survive template instantiation and are attributed to the instantiated function/lambda declarations.
- Risks: local-scope entities in instantiated default args are historically easy to lose/misbind.
- Study notes: each block checks the AST keeps `foo::a` as the default initializer after instantiation.
