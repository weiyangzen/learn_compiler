# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-initialization.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-initialization.cpp`
Validates copy initialization into a function call from a conversion operator, a temporary `Foo()`, and a named parameter `foo`. Important types are `Foo` and `Bar`; the main integration point is conversion + copy-init lowering into parameter-passing ABI.
