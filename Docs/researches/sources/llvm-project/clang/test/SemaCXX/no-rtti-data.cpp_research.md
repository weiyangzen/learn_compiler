# Research: sources/llvm-project/clang/test/SemaCXX/no-rtti-data.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/no-rtti-data.cpp`
Exercises `-fno-rtti-data`, which keeps some RTTI syntax valid but warns where runtime RTTI data is actually required. `dynamic_cast<D1*>`, `typeid(*b)`, and `typeid(br)` are the important probes; `dynamic_cast<void*>` and non-polymorphic `typeid(int)` remain allowed. This integrates with Sema’s RTTI-data-disabled warning path and is ABI-relevant because it models missing typeinfo emission rather than full `-fno-rtti`.
