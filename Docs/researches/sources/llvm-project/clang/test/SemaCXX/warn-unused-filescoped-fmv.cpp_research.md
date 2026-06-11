# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-filescoped-fmv.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-filescoped-fmv.cpp`
File-scope unused warning test for function multiversioning on Apple arm64. Only the `target_version("default")` implementation of an entirely unused FMV set should warn; a set referenced through `definite_user()` should not. This is linkage/codegen-oriented warning behavior.
