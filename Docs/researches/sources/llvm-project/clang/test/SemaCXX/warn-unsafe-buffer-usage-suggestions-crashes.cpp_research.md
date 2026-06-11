# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-suggestions-crashes.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-suggestions-crashes.cpp`
Single crash regression ensuring suggestion generation does not fail on parenthesized decay/reference patterns like `&(unsafe_pointer)[1]`. The global `unsafe_pointer` still gets the normal unsafe-pointer warning, and the call site gets only the access note.
