# Research: sources/llvm-project/clang/test/CodeCompletion/end-of-file.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/end-of-file.cpp`
Ensures code completion works at the final character of a file with no trailing newline. The only symbol is alias `foo`; completion at bare `f` must not crash or truncate the last buffer character.
