# Research: sources/llvm-project/clang/test/CodeGenCXX/variadic-templates.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/variadic-templates.cpp`
This file checks simple pack expansion semantics in IR: `get_num_types` returns `sizeof...(Types)`, and `test1::foo<>` handles an empty pack in an initializer list by still allocating a one-element array. Integration role is template-instantiation correctness for empty packs.
