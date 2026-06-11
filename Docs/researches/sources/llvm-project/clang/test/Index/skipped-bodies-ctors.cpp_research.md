# Research: sources/llvm-project/clang/test/Index/skipped-bodies-ctors.cpp

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/skipped-bodies-ctors.cpp`
Purpose: regression test that skipping bodies still honors constructor initializer semantics enough to avoid bogus reference-member diagnostics. Key symbol is template `Foo<T>` with constructor `Foo(int &a) : a(a) {}` and reference field `int &a`; global `bar` forms two temporaries. `CHECK-NOT` guards against “must explicitly initialize the reference,” so the study value is semantic completeness of constructor parsing under body skipping.
