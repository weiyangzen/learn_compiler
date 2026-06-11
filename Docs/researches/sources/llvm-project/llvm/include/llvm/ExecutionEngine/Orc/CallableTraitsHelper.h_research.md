# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CallableTraitsHelper.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/CallableTraitsHelper.h`
A pure template metaprogramming utility that extracts return and argument types from function objects, function pointers/references, and member-function pointers. Key symbols are `CallableTraitsHelper`, `detail::CallableArgInfoImpl`, and `CallableArgInfo`; dependencies are just `<tuple>` and `<type_traits>`. Integration-wise it supports higher-level ORC call wrappers and serializer adapters, and the main study point is that functor support works by inspecting `operator()`, so overloaded or templated call operators may not fit cleanly.
