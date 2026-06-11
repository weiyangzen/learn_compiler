# Research: sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p2-template-parameter.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/expr/expr.prim/expr.prim.lambda/p2-template-parameter.cpp`
- Small C++17 restriction test: a lambda expression cannot appear directly in a non-type template argument context here.
- The only symbol is `Nothing<[]() { return 0; }()>`. Integration is context restrictions on lambda expressions.
