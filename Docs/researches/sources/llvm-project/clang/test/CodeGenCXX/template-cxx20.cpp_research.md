# Research: sources/llvm-project/clang/test/CodeGenCXX/template-cxx20.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-cxx20.cpp`
Targets two C++20 regressions: a lambda/pack-instantiation path that must reach `S<TagSet<E,k>>::U()`, and a reference NTTP pack fold that must assign through `G`. The checked outputs are a call into `U()` and a store into the instantiated global `i`. This is mostly about template instantiation correctness under newer language machinery.
