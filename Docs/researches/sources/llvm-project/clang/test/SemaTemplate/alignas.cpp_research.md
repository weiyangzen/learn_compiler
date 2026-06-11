# Research: sources/llvm-project/clang/test/SemaTemplate/alignas.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/alignas.cpp`
No-diagnostics test for dependent `alignas` and pack expansion in alignment computation. `my_union<T...>` uses `alignas(T...)` and `max(sizeof(T)...)`, while `PR35028::Aligned<X,Alignment>` stacks several `alignas` specifiers to ensure the strongest valid alignment wins. Integration role is template instantiation of alignment attributes and compile-time layout queries.
