# Research: sources/llvm-project/clang/test/CodeGenCXX/type-metadata-memfun.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-metadata-memfun.cpp`
Under LTO and hidden visibility, only the hidden non-virtual member function `S1::f` should get `!type` metadata for its member-function-pointer type. `S2::f` is public via `lto_visibility_public`, and constructors/destructors are explicitly not the target here. The risk is over-annotating or missing member-function type metadata used by CFI/whole-program analysis.
