# Research: sources/llvm-project/clang/test/SemaTemplate/delegating-constructors.cpp

Source group: `group-006093-2d5ca3b57d7e`
Grouped report: `Docs/researches/groups/group-006093-2d5ca3b57d7e_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/delegating-constructors.cpp`
Purpose: tests delegating constructor semantics in templates, including detection of delegation cycles.

- Configuration: C++11 `%clang_cc1 -fsyntax-only -verify`.
- Important symbols: `PR10457::string`, templated array-ref constructor delegating to `string(str)`, `Foo(T,int) : Foo(i)`, `Document(T&&) : Document()`.
- Dependencies: delegating constructor rules and constructor-template instantiation.
- Integration role: catches invalid self-delegation through template instantiation while accepting valid delegating patterns.
- Risks: the `string` case is subtle because template argument `N` appears in the diagnostic (`string<6U>`).
- Study notes: contrast the cyclic `string` constructor with valid delegation in `Foo` and `Document`.
