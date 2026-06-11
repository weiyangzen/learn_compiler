# Research: sources/llvm-project/clang/test/SemaTemplate/temp-param-subst-linear.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp-param-subst-linear.cpp`
Performance-oriented template metaprogramming test intended to stay linear-time in parameter count. It uses `__make_integer_seq`, `TypeWrapper`, `Splitter`, `SplitAtIndex`, `Rep`, and `Concat` to split and rejoin a 16384-element `TypeList`, asserting sizes. Integration role is compile-time complexity regression coverage for parameter-pack splitting/substitution.
