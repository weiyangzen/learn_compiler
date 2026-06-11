# Research: sources/llvm-project/clang/test/CodeGenCXX/reference-bind-default-argument.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/reference-bind-default-argument.cpp`
Tiny semantic/codegen sanity test that a default argument `B()` can bind to `const A&` through inheritance with no diagnostics. Its integration role is guarding reference-binding rules for temporary-derived-to-base conversion without relying on any runtime behavior.
