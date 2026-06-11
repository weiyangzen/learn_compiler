# Research: sources/llvm-project/clang/test/SemaTemplate/inject-templated-friend-post.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/inject-templated-friend-post.cpp`
Purpose: codegen and diagnostic regression for injected friend operator definitions in class templates when declaration/definition order varies and optional explicit instantiation/prototype toggles are present. Key symbols are `Streamer<Foo>` and friend `operator<<`; integration is Itanium mangling/codegen plus redefinition diagnostics, with ABI relevance because FileCheck asserts the emitted symbol.
