# Research: sources/llvm-project/clang/test/CodeGenCXX/std-byte.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/std-byte.cpp`
Verifies TBAA modeling: `std::byte` should alias like `char`, but unrelated enums named `byte` in other namespaces should retain distinct type metadata. The important outputs are the `!tbaa` nodes `TBAA11` vs `TBAA12/14/16`. This is directly relevant to optimizer safety because incorrect alias classification can miscompile stores.
