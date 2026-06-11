# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-extern-template.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-extern-template.cpp`
Checks that even with `extern template class Foo<int>;`, Clang still emits the vftable needed by an `available_externally` constructor when allocating `new Foo<int>()` on Windows MSVC. Important pieces are `Base`, `Foo<T>`, `f()`, the emitted vftable, constructor, and scalar deleting destructor; study note: symbol availability and template instantiation ownership interact here more than runtime semantics.
