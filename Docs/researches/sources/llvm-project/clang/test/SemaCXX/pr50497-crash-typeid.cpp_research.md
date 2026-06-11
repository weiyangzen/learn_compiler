# Research: sources/llvm-project/clang/test/SemaCXX/pr50497-crash-typeid.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pr50497-crash-typeid.cpp`
No-diagnostics crash regression around `typeid` inside generic lambdas, including nested unevaluated `typeid((typeid(*ex), ex))`. `Ex` is polymorphic so RTTI lookup is meaningful. Integration is unevaluated-expression handling inside lambda templates.
