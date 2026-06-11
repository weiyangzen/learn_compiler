# Research: sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-trivial-base.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/sanitize-dtor-trivial-base.cpp`
Validates that when a base has a trivial destructor, the derived destructor directly poisons the base-class memory region after handling its own members. The study value is the direct byte-range poisoning rather than emitting a base dtor call.
