# Research: sources/llvm-project/clang/test/SemaTemplate/inject-templated-friend.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/inject-templated-friend.cpp`
Purpose: simpler predecessor of the reordered friend-injection test, ensuring friend `operator<<` is emitted and redefinitions are caught. Key symbols are `Streamer<Foo>`, inline declaration of `operator<<`, and explicit specialization of `Streamer<Foo>::operator()`; integration is friend injection and codegen emission.
