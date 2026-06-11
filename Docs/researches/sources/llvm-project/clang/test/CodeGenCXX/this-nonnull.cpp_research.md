# Research: sources/llvm-project/clang/test/CodeGenCXX/this-nonnull.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/this-nonnull.cpp`
Checks how Clang annotates the implicit `this` pointer when null-pointer deletion assumptions are enabled or disabled. `Struct::ReturnsVoid` should take `nonnull`/`dereferenceable` normally, but only `dereferenceable_or_null` with `-fno-delete-null-pointer-checks`. This matters to optimization soundness and any pass that interprets parameter attributes.
