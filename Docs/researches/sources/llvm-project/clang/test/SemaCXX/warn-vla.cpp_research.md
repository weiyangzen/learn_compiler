# Research: sources/llvm-project/clang/test/SemaCXX/warn-vla.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-vla.cpp`
Straightforward `-Wvla` C++ coverage for local VLAs, function parameters using VLA syntax, forward declarations, and templates. Important diagnostic structure is the pair of notes pointing to both the parameter supplying the bound and the declarator location.
